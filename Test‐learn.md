```js
/**
 * src/firebase/config.js
 * ------------------------------------------------------------------
 * Initializes the Firebase client SDK (Auth + Firestore). This is
 * where your actual project details plug in - see .env.example at
 * the project root for which values to fill in, from your own
 * Firebase project's console (Project settings -> your web app).
 *
 * Vite exposes any environment variable prefixed with VITE_ to
 * client code via `import.meta.env.VITE_*` (this is Vite's own
 * convention, not something we configured - it deliberately only
 * exposes VITE_-prefixed vars, so you never accidentally ship a
 * secret meant for the server into browser code).
 *
 * WITHOUT a real Firebase project's credentials in a `.env` file,
 * sign-up/sign-in will fail with a Firebase config error - this file
 * cannot work "out of the box" the way the rest of the app does,
 * because auth genuinely needs a real backend project behind it.
 * See README.md "Setting up Firebase" for the exact steps.
 * 
conditional Firebase initialization added.

File: config.js : uses the client SDK when VITE_FIREBASE_API_KEY is set; otherwise, if running in Node, it attempts to initialize firebase-admin using GOOGLE_APPLICATION_CREDENTIALS (or a local serviceAccountKeyUAT.json) and logs helpful messages when credentials are missing or unreadable.
 */

import { initializeApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';

export let auth = null;
export let db = null;

const clientApiKey = import.meta.env.VITE_FIREBASE_API_KEY || '';

(async () => {
  if (clientApiKey) {
    const firebaseConfig = {
      apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
      authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
      projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
      storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
      messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
      appId: import.meta.env.VITE_FIREBASE_APP_ID,
    };

    const app = initializeApp(firebaseConfig);
    auth = getAuth(app);
    db = getFirestore(app);
    return;
  }

  // If we get here the client API key is empty. Attempt server-side admin
  // initialization if running in Node and GOOGLE_APPLICATION_CREDENTIALS is
  // available (or a local service account file exists).
  if (typeof window === 'undefined') {
    try {
      const adminImport = await import('firebase-admin');
      const admin = adminImport.default ?? adminImport;
      const fs = await import('fs');
      const path = await import('path');
      const { fileURLToPath } = await import('url');

      const __filename = fileURLToPath(import.meta.url);
      const __dirname = path.dirname(__filename);

      let serviceAccount = null;

      if (process.env.GOOGLE_APPLICATION_CREDENTIALS) {
        const credPath = process.env.GOOGLE_APPLICATION_CREDENTIALS;
        try {
          const content = fs.readFileSync(credPath, 'utf8');
          serviceAccount = JSON.parse(content);
        } catch (err) {
          console.error('Failed to read GOOGLE_APPLICATION_CREDENTIALS file:', err);
        }
      } else {
        const localPath = path.join(__dirname, 'serviceAccountKeyUAT.json');
        if (fs.existsSync(localPath)) {
          try {
            const content = fs.readFileSync(localPath, 'utf8');
            serviceAccount = JSON.parse(content);
          } catch (err) {
            console.error('Failed to read local service account file:', err);
          }
        } else {
          console.log('VITE_FIREBASE_API_KEY is empty and GOOGLE_APPLICATION_CREDENTIALS is not set.');
        }
      }

      if (serviceAccount) {
        admin.initializeApp({
          credential: admin.credential.cert(serviceAccount),
        });
        db = admin.firestore();
      }
    } catch (err) {
      console.error('Error initializing Firebase Admin SDK:', err);
    }
    return;
  }

  // Running in browser and no client API key: nothing we can do here.
  console.warn('VITE_FIREBASE_API_KEY is empty and no server-side credentials available. Firebase not initialized.');
})();
```

```js
/**
 * src/context/AuthContext.jsx
 * ------------------------------------------------------------------
 * React Context = a way to make a value (here: the logged-in user +
 * their role) available to ANY component in the tree without passing
 * it down as props through every layer in between ("prop drilling").
 * AuthProvider wraps the whole app once in main.jsx; any component
 * anywhere can then call useAuth() to read { user, profile, ... }.
 *
 * WHAT'S STORED WHERE:
 *   Firebase Auth   -> identity (email + password), via the SDK
 *   Firestore doc    -> everything ELSE about the user: their role
 *   `users/{uid}`       (admin/editor/viewer) and their active
 *                       session device IDs, per your requirement to
 *                       store "user details ... with all the
 *                       permission" in Firestore.
 *
 * SESSION LIMIT (max 2 devices per account):
 * Each browser has a random device ID (utils/deviceId.js). On sign
 * in, we check the user's Firestore doc: if this device is already
 * known, let it through; if there's room (<2 devices), register it;
 * otherwise block the sign-in with a friendly message. Read the
 * honesty note in deviceId.js - this is a demo-level cap enforced by
 * client code, not a tamper-proof security boundary (a real one
 * needs server-issued tokens / Cloud Functions).
 */

import { createContext, useContext, useEffect, useState } from 'react';
import {
  createUserWithEmailAndPassword,
  signInWithEmailAndPassword,
  signOut as firebaseSignOut,
  onAuthStateChanged,
} from 'firebase/auth';
import { doc, setDoc, getDoc, updateDoc, onSnapshot, serverTimestamp, arrayUnion } from 'firebase/firestore';
import { auth, db } from '../firebase/config.js';
import { getDeviceId } from '../utils/deviceId.js';

const MAX_DEVICES = 2;

const AuthContext = createContext(null);

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null);       // Firebase Auth user object (or null)
  const [profile, setProfile] = useState(null);  // Firestore users/{uid} doc: { email, role, sessions }
  const [loading, setLoading] = useState(true);

  // Runs once on mount. onAuthStateChanged fires immediately with the
  // current auth state, then again on every sign-in/out - this is
  // how the app "remembers" you're logged in across page refreshes.
  useEffect(() => {
    if (!auth) return; // auth may be null until firebase config initializes
    const unsubscribeAuth = onAuthStateChanged(auth, (firebaseUser) => {
      setUser(firebaseUser);
      setLoading(false);
    });
    return unsubscribeAuth;
  }, [auth]);

  // Whenever the logged-in user changes, subscribe to their Firestore
  // profile doc in real time (onSnapshot, not one-time getDoc) - so
  // if an admin changes someone's role, that person's UI updates
  // live, without needing to refresh or sign out/in again.
  useEffect(() => {
    if (!user || !db) {
      setProfile(null);
      return;
    }
    const unsubscribeProfile = onSnapshot(doc(db, 'users', user.uid), (snap) => {
      setProfile(snap.exists() ? snap.data() : null);
    });
    return unsubscribeProfile;
  }, [user, db]);

  async function signUp(email, password) {
    const credential = await createUserWithEmailAndPassword(auth, email, password);
    const deviceId = getDeviceId();
    // New accounts default to "viewer" - an admin has to promote
    // someone to "editor" or "admin" afterwards (see /admin/users).
    await setDoc(doc(db, 'users', credential.user.uid), {
      email,
      role: 'viewer',
      createdAt: serverTimestamp(),
      sessions: [deviceId],
    });
  }

  async function signIn(email, password) {
    const credential = await signInWithEmailAndPassword(auth, email, password);
    const deviceId = getDeviceId();
    const userRef = doc(db, 'users', credential.user.uid);
    const snap = await getDoc(userRef);
    const sessions = snap.exists() ? snap.data().sessions || [] : [];

    if (sessions.includes(deviceId)) {
      return; // already a known device - nothing more to do
    }

    if (sessions.length >= MAX_DEVICES) {
      // Over the limit - sign back out immediately so the browser
      // doesn't end up in a half-authenticated state, then surface a
      // clear, friendly reason to the sign-in form.
      await firebaseSignOut(auth);
      const error = new Error(
        `To keep LearnTogether fast and fair for everyone, each account can be signed in on up to ${MAX_DEVICES} devices at a time. This account is already using its limit - sign out on another device first, or contact an admin.`
      );
      error.code = 'session-limit-reached';
      throw error;
    }

    await updateDoc(userRef, { sessions: arrayUnion(deviceId) });
  }

  async function signOutCurrentDevice() {
    if (user) {
      const deviceId = getDeviceId();
      const userRef = doc(db, 'users', user.uid);
      const snap = await getDoc(userRef);
      if (snap.exists()) {
        const remaining = (snap.data().sessions || []).filter((id) => id !== deviceId);
        await updateDoc(userRef, { sessions: remaining });
      }
    }
    await firebaseSignOut(auth);
  }

  /** Frees up every OTHER device slot, keeping only this one - lets
   * someone locked out on a new device reclaim access themselves. */
  async function signOutOtherDevices() {
    if (!user) return;
    await updateDoc(doc(db, 'users', user.uid), { sessions: [getDeviceId()] });
  }

  const value = {
    user,
    profile,
    role: profile?.role ?? 'viewer',
    loading,
    signUp,
    signIn,
    signOutCurrentDevice,
    signOutOtherDevices,
  };

  return <AuthContext.Provider value={value}>{children}</AuthContext.Provider>;
}

/** Hook every component uses to read auth state: `const { user, role } = useAuth();` */
export function useAuth() {
  const ctx = useContext(AuthContext);
  if (!ctx) throw new Error('useAuth must be used inside <AuthProvider>');
  return ctx;
}
```