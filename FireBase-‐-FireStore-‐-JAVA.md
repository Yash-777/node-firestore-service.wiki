
Java 17 using the Firebase Admin SDK, we can map Firestore documents to Map<String, Object> to match your JavaScript structures.

```java
import com.google.api.core.ApiFuture;
import com.google.auth.oauth2.GoogleCredentials;
import com.google.cloud.firestore.CollectionReference;
import com.google.cloud.firestore.DocumentReference;
import com.google.cloud.firestore.DocumentSnapshot;
import com.google.cloud.firestore.Firestore;
import com.google.cloud.firestore.QueryDocumentSnapshot;
import com.google.cloud.firestore.QuerySnapshot;
import com.google.firebase.FirebaseApp;
import com.google.firebase.FirebaseOptions;
import com.google.firebase.cloud.FirestoreClient;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ExecutionException;

public class FireBaseFireStore {

    // Store Firestore instance as a class member to reuse the connection
    private Firestore db;

    public static void main(String[] args) throws Exception {
        System.out.println("Java Version:" + System.getProperty("java.version"));
        System.out.println("Java Runtime Version:" + System.getProperty("java.runtime.version"));

        FireBaseFireStore service = new FireBaseFireStore();
        service.init();

        // Example executions:
        // List<Map<String, Object>> countries = service.getAllCountriesByLocale("en");
        // Map<String, Object> country = service.getCountryWithCities("en", "US");
    }

    public void init() throws FileNotFoundException {
        String firebasePath = System.getProperty("user.dir") + "/service_dev.json";
        File file = new File(firebasePath);

        if (!file.exists()) {
            throw new FileNotFoundException("File not found at: " + firebasePath);
        }

        try (FileInputStream fis = new FileInputStream(file)) {
            FirebaseOptions options = new FirebaseOptions.Builder()
                    .setCredentials(GoogleCredentials.fromStream(fis))
                    .build();

            FirebaseApp.initializeApp(options);
            
            // Initialize the class-level Firestore instance once
            this.db = FirestoreClient.getFirestore();
            System.out.println("Firebase set up successfully");
        } catch (Exception e) {
            System.err.println("Exception Occurred While Creating Firebase Connection: " + e.getMessage());
        }
    }

    // --- Private Reference Helpers (Equivalent to JS functions) ---

    private CollectionReference getCountriesCollection(String languageCode) {
        return db.collection("msterPathCountries")
                .document("masterDoc")
                .collection(languageCode);
    }

    private DocumentReference getCountryCollectionDoc(String languageCode, String countryCode) {
        return db.collection("msterPathCountries")
                .document("masterDoc")
                .collection(languageCode)
                .document(countryCode);
    }

    private CollectionReference getLanguageCollection(String countryCode, String languageCode) {
        return db.collection("msterPathCities")
                .document(countryCode)
                .collection(languageCode);
    }

    // --- Core Methods ---

    /**
     * Retrieves all country documents residing in a locale-specific subcollection.
     * Maps each document to a key-value Map and appends an empty cities array.
     *
     * <p><strong>Important Implementation Notes:</strong></p>
     * <ul>
     *   <li><strong>Blocking Wait:</strong> `future.get()` blocks the executing thread until 
     *       Firestore completes the query. It is a synchronous wait for asynchronous tasks.</li>
     *   <li><strong>Data Safety:</strong> We wrap `document.getData()` in `new HashMap<>()` because the 
     *       original returned map is immutable; this prevents {@link UnsupportedOperationException} 
     *       when injecting the dynamic `"id"` and `"cities"` fields.</li>
     * </ul>
     *
     * @param languageCode The ISO locale subcollection code (e.g., "en", "es").
     * @return A list of mapped country objects, or an empty list if no records are found.
     * @throws InterruptedException If the executing thread is interrupted during waiting.
     * @throws ExecutionException   If Firestore encounters an internal execution error.
     */
    public List<Map<String, Object>> getAllCountriesByLocale(String languageCode) 
            throws InterruptedException, ExecutionException {
        
        CollectionReference collectionRef = getCountriesCollection(languageCode);
        ApiFuture<QuerySnapshot> future = collectionRef.get();
        QuerySnapshot querySnapshot = future.get(); // Blocks until resolved

        List<Map<String, Object>> countries = new ArrayList<>();
        for (QueryDocumentSnapshot document : querySnapshot.getDocuments()) {
            Map<String, Object> countryData = new HashMap<>(document.getData());
            countryData.put("id", document.getId());
            countryData.put("cities", new ArrayList<>()); // For GraphQL schema compliance
            countries.add(countryData);
        }
        return countries;
    }

    /**
     * Retrieves a single country document and its associated subcollection of cities in parallel.
     *
     * <p><strong>Important Implementation Notes:</strong></p>
     * <ul>
     *   <li><strong>Promise.all Equivalent (Asynchronous Parallelization):</strong> By declaring 
     *       and initializing both `ApiFuture` objects *before* calling `.get()` on either of them, 
     *       both network requests are dispatched concurrently. The total response time is bounded 
     *       by the slower of the two requests, rather than their sum.</li>
     *   <li><strong>Null Checks:</strong> If the country document does not exist, the method returns null.</li>
     * </ul>
     *
     * @param languageCode The locale subcollection code.
     * @param countryCode  The targeted country code (document ID).
     * @return A mapped country object containing its loaded nested list of cities, or null.
     * @throws InterruptedException If any future retrieval is interrupted.
     * @throws ExecutionException   If a database fetch error occurs.
     */
    public Map<String, Object> getCountryWithCities(String languageCode, String countryCode) 
            throws InterruptedException, ExecutionException {
        
        DocumentReference countryRef = getCountryCollectionDoc(languageCode, countryCode);
        CollectionReference cityCollectionRef = getLanguageCollection(countryCode, languageCode);

        // Dispatches concurrent network requests in parallel (Promise.all behavior)
        ApiFuture<DocumentSnapshot> countryFuture = countryRef.get();
        ApiFuture<QuerySnapshot> citiesFuture = cityCollectionRef.get();

        // Resolves simultaneously
        DocumentSnapshot countrySnap = countryFuture.get();
        QuerySnapshot citiesSnap = citiesFuture.get();

        if (!countrySnap.exists()) {
            return null;
        }

        // Map Country Data
        Map<String, Object> countryObj = new HashMap<>(countrySnap.getData());
        countryObj.put("id", countrySnap.getId());

        // Map Cities Data
        List<Map<String, Object>> citiesList = new ArrayList<>();
        for (QueryDocumentSnapshot cityDoc : citiesSnap.getDocuments()) {
            Map<String, Object> cityData = new HashMap<>(cityDoc.getData());
            cityData.put("id", cityDoc.getId());
            citiesList.add(cityData);
        }
        
        countryObj.put("cities", citiesList);
        return countryObj;
    }
}
```