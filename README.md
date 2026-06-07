# 🗺️ Lab 13 — Application de Localisation avec OpenStreetMap

> **Cours** : Programmation Mobile — Android avec Java  
> **Étudiant** : Zakaria Aouinati  
> **École** : ENSA Marrakech  
> **Date** : Juin 2025  

---

## 📋 Table des matières

1. [Objectifs & concepts clés](#-objectifs--concepts-clés)
2. [Prérequis](#-prérequis)
3. [Architecture de l'application](#-architecture-de-lapplication)
4. [Étape 1 — Configuration du projet](#-étape-1--configuration-du-projet)
5. [Étape 2 — Interface utilisateur (XML)](#-étape-2--interface-utilisateur-xml)
6. [Étape 3 — MainActivity.java](#-étape-3--mainactivityjava)
7. [Étape 4 — GoogleMapActivity.java](#-étape-4--googlemapactivityjava)
8. [Étape 5 — Backend PHP/MySQL](#-étape-5--backend-phpmysql)
9. [Étape 6 — Tests et débogage](#-étape-6--tester-lapplication)
10. [Bonnes pratiques et optimisations](#-bonnes-pratiques-et-optimisations)
11. [Conclusion](#-conclusion)

---

## 🎯 Objectifs & concepts clés

- Gérer les **permissions Android en runtime** (ACCESS_FINE_LOCATION, READ_PHONE_STATE)
- Utiliser les **services de localisation Android** (`LocationManager`, `LocationListener`)
- Intégrer **OpenStreetMap** dans une application Android via la librairie **OSMDroid**
- Communiquer avec un serveur local via **Volley** (requêtes HTTP POST/GET)
- Manipuler des données **JSON** (envoi et réception)
- Créer une architecture complète **Android ↔ PHP ↔ MySQL**

---

## 🛠️ Prérequis

| Outil | Rôle |
|---|---|
| Android Studio (version récente) | IDE principal |
| Émulateur Android ou appareil physique | Environnement de test |
| XAMPP ou WAMP | Serveur web local (Apache + MySQL + PHP) |
| Connaissances de base Android/Java | Requis |

---

## 🏗️ Architecture de l'application

```
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION ANDROID                      │
│                                                             │
│   ┌──────────────────┐         ┌──────────────────────┐    │
│   │  MainActivity    │         │  GoogleMapActivity   │    │
│   │                  │         │                      │    │
│   │ • Permissions    │─────────► • OSMDroid MapView   │    │
│   │ • LocationManager│ Intent  │ • Markers            │    │
│   │ • Volley POST    │         │ • Volley GET (JSON)  │    │
│   └────────┬─────────┘         └──────────┬───────────┘    │
└────────────┼──────────────────────────────┼────────────────┘
             │ HTTP POST                    │ HTTP GET
             ▼                             ▼
┌─────────────────────────────────────────────────────────────┐
│                   BACKEND (XAMPP - localhost)               │
│                                                             │
│   createPosition.php          getPosition.php               │
│   (INSERT INTO positions)     (SELECT * FROM positions)     │
│                    │                  │                     │
│                    └────────┬─────────┘                     │
│                             ▼                               │
│                    Base de données MySQL                    │
│                    map_project / positions                  │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Étape 1 — Configuration du projet

### 1.1 Créer le projet Android Studio

```
Android Studio → New Project → Empty Activity
├── Nom         : MapApplication
├── Package     : com.example.mapapplication
├── Langage     : Java
└── SDK minimum : API 24 (Android 7.0)
```

### 1.2 `app/build.gradle.kts`

```kotlin
plugins {
    alias(libs.plugins.android.application)
}

android {
    namespace = "com.example.mapapplication"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.mapapplication"
        minSdk = 24        // Android 7.0 — large compatibilité
        targetSdk = 34     // API récente pour les meilleures pratiques
        versionCode = 1
        versionName = "1.0"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }
}

dependencies {
    implementation(libs.appcompat)         // Support fonctionnalités récentes
    implementation(libs.material)          // Composants Material Design
    implementation(libs.activity)          // API Activity moderne
    implementation(libs.constraintlayout)  // Layout flexible et performant

    testImplementation(libs.junit)
    androidTestImplementation(libs.ext.junit)
    androidTestImplementation(libs.espresso.core)

    implementation(libs.volley)     // Requêtes HTTP asynchrones
    implementation(libs.maps.core)  // Support de base pour les cartes
    implementation(libs.osmdroid)   // OpenStreetMap pour Android
}
```

> 💡 **Remarque** : Ce fichier utilise le **Kotlin DSL** (`build.gradle.kts`), qui offre une meilleure vérification de type et auto-complétion par rapport au Groovy traditionnel. Les dépendances sont référencées via le catalogue de versions (`libs`) pour une gestion centralisée.

### 1.3 `AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <!-- Localisation précise via GPS -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <!-- Localisation approximative via réseau -->
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <!-- Identifiant unique de l'appareil -->
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <!-- Communication réseau -->
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:networkSecurityConfig="@xml/network_security_config"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.MapApplication"
        tools:targetApi="31">

        <!-- Activité principale (point d'entrée) -->
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- Activité de la carte (accès interne uniquement) -->
        <activity
            android:name=".GoogleMapActivity"
            android:exported="false" />

    </application>
</manifest>
```

**Explication des permissions :**

| Permission | Rôle |
|---|---|
| `ACCESS_FINE_LOCATION` | Localisation précise via GPS |
| `ACCESS_COARSE_LOCATION` | Localisation approximative via réseau Wi-Fi/4G |
| `READ_PHONE_STATE` | Accès à l'identifiant de l'appareil |
| `INTERNET` | Communication avec le serveur + téléchargement des tuiles OSM |

> ⚠️ Depuis Android 6.0 (API 23), ces permissions sont **dangereuses** et doivent être demandées à l'exécution en plus d'être déclarées dans le Manifest.

### 1.4 `res/xml/network_security_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <!-- 10.0.2.2 = localhost (127.0.0.1) vu depuis l'émulateur Android -->
        <domain includeSubdomains="true">10.0.2.2</domain>
    </domain-config>
</network-security-config>
```

> 💡 **Pourquoi ?** Depuis Android 9 (API 28), le trafic HTTP non sécurisé est **bloqué par défaut**. Cette configuration autorise explicitement les requêtes HTTP vers `10.0.2.2` (l'adresse spéciale de l'émulateur qui pointe vers `localhost` sur la machine hôte).  
> ⚠️ En production : utiliser **HTTPS** pour toutes les communications.

---

## 🎨 Étape 2 — Interface utilisateur (XML)

### 2.1 `res/layout/activity_main.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <!-- Bouton centré pour ouvrir la carte -->
    <Button
        android:id="@+id/btnMap"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Afficher La Map"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.5"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.5" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

> Le `ConstraintLayout` est le layout recommandé par Google pour les interfaces complexes, plus performant que les layouts imbriqués. Le bouton est centré via les contraintes `Start`, `End`, `Top`, `Bottom` avec un bias de `0.5`.

### 2.2 `res/layout/activity_google_map.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".GoogleMapActivity">

    <!-- MapView OSMDroid occupe tout l'écran -->
    <org.osmdroid.views.MapView
        android:id="@+id/map"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### 2.3 Ressource marqueur

Placer une image PNG dans `app/src/main/res/drawable/marker.png`.

> 💡 **Conseil** : Utilisez une image d'environ 48×48dp et fournissez des versions pour les différentes densités d'écran (`ldpi`, `mdpi`, `hdpi`, `xhdpi`, `xxhdpi`) pour un rendu optimal sur tous les appareils.

---

## 📱 Étape 3 — `MainActivity.java`

```java
package com.example.mapapplication;

import android.Manifest;
import android.content.Context;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.location.Location;
import android.location.LocationListener;
import android.location.LocationManager;
import android.os.Bundle;
import android.provider.Settings;
import android.telephony.TelephonyManager;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

import com.android.volley.AuthFailureError;
import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.VolleyError;
import com.android.volley.toolbox.StringRequest;
import com.android.volley.toolbox.Volley;

import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.HashMap;
import java.util.Map;

public class MainActivity extends AppCompatActivity {

    // ── Variables d'instance ──────────────────────────────────────────────────
    private Button btnMap;
    private double latitude;    // Latitude GPS courante
    private double longitude;   // Longitude GPS courante
    private double altitude;    // Altitude courante (mètres)
    private float  accuracy;    // Précision de la localisation (mètres)

    RequestQueue   requestQueue;   // File d'attente Volley pour les requêtes HTTP
    LocationManager locationManager; // Gestionnaire de localisation Android

    // URL du script PHP d'insertion (10.0.2.2 = localhost depuis l'émulateur)
    String insertUrl = "http://10.0.2.2/map_project/createPosition.php";

    private static final int PERMISSION_REQUEST_CODE = 100;

    // ── Cycle de vie ──────────────────────────────────────────────────────────
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // Initialisation de Volley
        requestQueue = Volley.newRequestQueue(getApplicationContext());

        // Obtention du service de localisation Android
        locationManager = (LocationManager) getSystemService(Context.LOCATION_SERVICE);

        // Liaison du bouton et gestion du clic
        btnMap = findViewById(R.id.btnMap);
        btnMap.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // Ouvrir l'activité de la carte
                startActivity(new Intent(MainActivity.this, GoogleMapActivity.class));
            }
        });

        // Vérification des permissions au démarrage
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
                != PackageManager.PERMISSION_GRANTED
            || ContextCompat.checkSelfPermission(this, Manifest.permission.READ_PHONE_STATE)
                != PackageManager.PERMISSION_GRANTED) {

            // Demander les permissions à l'utilisateur
            ActivityCompat.requestPermissions(this,
                    new String[]{
                            Manifest.permission.ACCESS_FINE_LOCATION,
                            Manifest.permission.ACCESS_COARSE_LOCATION,
                            Manifest.permission.READ_PHONE_STATE
                    }, PERMISSION_REQUEST_CODE);
        } else {
            // Permissions déjà accordées → démarrer la localisation
            startLocationUpdates();
        }
    }

    // ── Localisation ──────────────────────────────────────────────────────────

    /**
     * Configure et démarre les mises à jour GPS périodiques.
     * Intervalle minimum : 60 000 ms (1 min) | Distance minimum : 150 m
     */
    private void startLocationUpdates() {
        if (ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION)
                != PackageManager.PERMISSION_GRANTED
            && ActivityCompat.checkSelfPermission(this, Manifest.permission.ACCESS_COARSE_LOCATION)
                != PackageManager.PERMISSION_GRANTED) {
            return; // Sécurité : ne pas continuer sans permission
        }

        locationManager.requestLocationUpdates(
                LocationManager.GPS_PROVIDER,
                60000,   // Intervalle min entre mises à jour (ms)
                150,     // Distance min entre mises à jour (m)
                new LocationListener() {
                    @Override
                    public void onLocationChanged(@NonNull Location location) {
                        // Extraction des données GPS
                        latitude  = location.getLatitude();
                        longitude = location.getLongitude();
                        altitude  = location.getAltitude();
                        accuracy  = location.getAccuracy();

                        // Message de notification avec les coordonnées
                        String msg = String.format(
                                getResources().getString(R.string.new_location),
                                latitude, longitude, altitude, accuracy);

                        // Envoi des coordonnées au serveur
                        addPosition(latitude, longitude);

                        // Affichage d'un Toast de confirmation
                        Toast.makeText(getApplicationContext(), msg, Toast.LENGTH_LONG).show();
                    }

                    @Override
                    public void onStatusChanged(String provider, int status, Bundle extras) {
                        // Appelé quand le statut du fournisseur change
                        // (GPS disponible / temporairement indisponible / hors service)
                    }

                    @Override
                    public void onProviderEnabled(@NonNull String provider) {
                        // Appelé quand l'utilisateur active le GPS
                    }

                    @Override
                    public void onProviderDisabled(@NonNull String provider) {
                        // Appelé quand l'utilisateur désactive le GPS
                    }
                }
        );
    }

    // ── Permissions ───────────────────────────────────────────────────────────

    /**
     * Traite la réponse de l'utilisateur à la boîte de dialogue de permission.
     */
    @Override
    public void onRequestPermissionsResult(int requestCode,
                                           @NonNull String[] permissions,
                                           @NonNull int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (requestCode == PERMISSION_REQUEST_CODE) {
            if (grantResults.length > 0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                startLocationUpdates(); // Permission accordée
            } else {
                Toast.makeText(this,
                        "Permission refusée. L'application ne peut pas fonctionner.",
                        Toast.LENGTH_SHORT).show();
            }
        }
    }

    // ── Réseau ────────────────────────────────────────────────────────────────

    /**
     * Envoie les coordonnées GPS au serveur via une requête HTTP POST (Volley).
     *
     * @param lat Latitude à envoyer
     * @param lon Longitude à envoyer
     */
    void addPosition(final double lat, final double lon) {
        StringRequest request = new StringRequest(
                Request.Method.POST,
                insertUrl,
                new Response.Listener<String>() {
                    @Override
                    public void onResponse(String response) {
                        // Réponse du serveur (succès)
                        // Amélioration possible : afficher un log ou confirmer à l'utilisateur
                    }
                },
                new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {
                        // Erreur réseau
                        // Amélioration possible : afficher un Toast d'erreur
                    }
                }
        ) {
            @Override
            protected Map<String, String> getParams() throws AuthFailureError {
                HashMap<String, String> params = new HashMap<>();
                SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

                params.put("latitude",  String.valueOf(lat));
                params.put("longitude", String.valueOf(lon));
                params.put("date",      sdf.format(new Date()));

                // Utilisation d'ANDROID_ID au lieu de l'IMEI
                // → Pas besoin de permissions supplémentaires
                // → Unique par installation de l'application
                String androidId = Settings.Secure.getString(
                        getContentResolver(),
                        Settings.Secure.ANDROID_ID
                );
                params.put("imei", androidId); // Nom conservé pour compatibilité backend

                return params;
            }
        };

        // Ajout de la requête à la file d'attente Volley
        requestQueue.add(request);
    }
}
```

**Points techniques clés :**

| Concept | Détail |
|---|---|
| `checkSelfPermission` | Vérifie si la permission est déjà accordée |
| `requestPermissions` | Affiche la boîte de dialogue système de demande |
| `onRequestPermissionsResult` | Traite la réponse de l'utilisateur |
| `GPS_PROVIDER` | Fournisseur précis (GPS matériel) |
| `60000 ms / 150 m` | Compromis précision ↔ économie de batterie |
| `ANDROID_ID` | Identifiant unique par installation, sans permissions supplémentaires |
| `Volley StringRequest` | Requête HTTP POST asynchrone avec paramètres |

---

## 🗺️ Étape 4 — `GoogleMapActivity.java`

```java
package com.example.mapapplication;

import android.graphics.Bitmap;
import android.graphics.drawable.BitmapDrawable;
import android.graphics.drawable.Drawable;
import android.os.Bundle;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.VolleyError;
import com.android.volley.toolbox.JsonObjectRequest;
import com.android.volley.toolbox.Volley;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

import org.osmdroid.config.Configuration;
import org.osmdroid.tileprovider.tilesource.TileSourceFactory;
import org.osmdroid.util.GeoPoint;
import org.osmdroid.views.MapView;
import org.osmdroid.views.overlay.Marker;

public class GoogleMapActivity extends AppCompatActivity {

    // ── Variables d'instance ──────────────────────────────────────────────────
    private MapView      map;           // Vue de carte OSMDroid
    private RequestQueue requestQueue;  // File d'attente Volley

    // URL du script PHP de récupération des positions
    private String showUrl = "http://10.0.2.2/map_project/getPosition.php";

    // ── Cycle de vie ──────────────────────────────────────────────────────────
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // ⚠️ Configuration OSMDroid obligatoire avant d'utiliser MapView
        // Configure le cache des tuiles et les préférences utilisateur
        Configuration.getInstance().load(
                getApplicationContext(),
                getSharedPreferences("prefs", MODE_PRIVATE)
        );

        setContentView(R.layout.activity_google_map);

        // ── Configuration de la carte ─────────────────────────────────────────
        map = findViewById(R.id.map);
        map.setTileSource(TileSourceFactory.MAPNIK); // Style standard OpenStreetMap
        map.setBuiltInZoomControls(true);            // Boutons +/- de zoom
        map.setMultiTouchControls(true);             // Pinch-to-zoom et gestes multi-touch

        // Position et zoom initiaux
        map.getController().setZoom(15.0);           // 15 = niveau ville/quartier
        map.getController().setCenter(new GeoPoint(37.272525, -122.12106)); // Coordonnées par défaut

        // ── Chargement des positions ──────────────────────────────────────────
        requestQueue = Volley.newRequestQueue(getApplicationContext());
        loadPositions();
    }

    // ── Chargement des marqueurs ──────────────────────────────────────────────

    /**
     * Récupère les positions enregistrées depuis le serveur PHP
     * et affiche un marqueur sur la carte pour chacune d'elles.
     */
    private void loadPositions() {
        JsonObjectRequest jsonObjectRequest = new JsonObjectRequest(
                Request.Method.POST,
                showUrl,
                null,  // Pas de body JSON à envoyer
                new Response.Listener<JSONObject>() {
                    @Override
                    public void onResponse(JSONObject response) {
                        try {
                            // Extraction du tableau de positions depuis la réponse JSON
                            JSONArray positions = response.getJSONArray("positions");

                            for (int i = 0; i < positions.length(); i++) {
                                JSONObject position = positions.getJSONObject(i);
                                double lat = position.getDouble("latitude");
                                double lng = position.getDouble("longitude");

                                // ── Création du marqueur ──────────────────────
                                Marker marker = new Marker(map);
                                marker.setPosition(new GeoPoint(lat, lng));
                                marker.setTitle("Marker " + (i + 1));

                                // Chargement et redimensionnement de l'icône
                                Drawable original = getResources().getDrawable(R.drawable.marker);
                                Bitmap bitmap = ((BitmapDrawable) original).getBitmap();
                                Bitmap scaledBitmap = Bitmap.createScaledBitmap(bitmap, 80, 80, false);
                                marker.setIcon(new BitmapDrawable(getResources(), scaledBitmap));

                                // Ancrage : bas du marqueur = point géographique exact
                                marker.setAnchor(Marker.ANCHOR_CENTER, Marker.ANCHOR_BOTTOM);

                                // Ajout à la carte
                                map.getOverlays().add(marker);

                                // Toast de débogage (à supprimer en production)
                                Toast.makeText(getApplicationContext(),
                                        "Lat : " + lat + " Lng : " + lng,
                                        Toast.LENGTH_SHORT).show();
                            }

                            // Rafraîchir la carte pour afficher tous les marqueurs
                            map.invalidate();

                        } catch (JSONException e) {
                            e.printStackTrace();
                        }
                    }
                },
                new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {
                        error.printStackTrace();
                    }
                }
        );

        requestQueue.add(jsonObjectRequest);
    }

    // ── Cycle de vie de la carte ──────────────────────────────────────────────

    @Override
    protected void onResume() {
        super.onResume();
        map.onResume(); // Nécessaire pour OSMDroid
    }

    @Override
    protected void onPause() {
        super.onPause();
        map.onPause(); // Libère les ressources quand l'activité passe en arrière-plan
    }
}
```

**Points techniques clés :**

| Concept | Détail |
|---|---|
| `Configuration.getInstance().load()` | Initialisation obligatoire d'OSMDroid (cache, préférences) |
| `TileSourceFactory.MAPNIK` | Style standard OpenStreetMap (autres : CYCLEMAP, HIKEBIKEMAP…) |
| `setZoom(15.0)` | Niveau ville/quartier (0 = monde, 22 = bâtiment) |
| `JsonObjectRequest` | Requête Volley qui parse automatiquement la réponse JSON |
| `ANCHOR_CENTER / ANCHOR_BOTTOM` | Le bas du marqueur pointe exactement sur le point géographique |
| `map.invalidate()` | Force le rechargement visuel de la carte |
| `onResume / onPause` | Gestion correcte du cycle de vie des ressources OSMDroid |

---

## 🐘 Étape 5 — Backend PHP/MySQL

### 5.1 Configurer la base de données

1. Démarrer **XAMPP** (Apache + MySQL)
2. Ouvrir **phpMyAdmin** → créer la base `map_project`
3. Exécuter le SQL suivant :

```sql
CREATE TABLE `positions` (
  `id`        INT(11)      NOT NULL AUTO_INCREMENT,
  `latitude`  DOUBLE       NOT NULL,
  `longitude` DOUBLE       NOT NULL,
  `date`      DATETIME     NOT NULL,
  `imei`      VARCHAR(50)  NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

**Structure de la table :**

| Colonne | Type | Rôle |
|---|---|---|
| `id` | INT AUTO_INCREMENT | Identifiant unique |
| `latitude` | DOUBLE | Coordonnée latitude décimale |
| `longitude` | DOUBLE | Coordonnée longitude décimale |
| `date` | DATETIME | Horodatage de l'enregistrement |
| `imei` | VARCHAR(50) | Identifiant unique de l'appareil (ANDROID_ID) |

### 5.2 `htdocs/map_project/createPosition.php`

```php
<?php
// Paramètres de connexion à la base de données
$host    = "localhost";
$db_name = "map_project";
$username = "root";
$password = ""; // Vide par défaut sur XAMPP

try {
    // Connexion PDO avec gestion d'erreurs par exceptions
    $conn = new PDO("mysql:host=$host;dbname=$db_name", $username, $password);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    echo "Erreur de connexion : " . $e->getMessage();
    die();
}

// Récupération et validation des données POST
$latitude  = isset($_POST['latitude'])  ? $_POST['latitude']  : null;
$longitude = isset($_POST['longitude']) ? $_POST['longitude'] : null;
$date      = isset($_POST['date'])      ? $_POST['date']      : null;
$imei      = isset($_POST['imei'])      ? $_POST['imei']      : null;

// Vérification de la présence de toutes les données requises
if ($latitude === null || $longitude === null || $date === null || $imei === null) {
    echo json_encode(["success" => false, "message" => "Données manquantes"]);
    exit;
}

// Insertion sécurisée avec requête préparée (protection contre les injections SQL)
try {
    $stmt = $conn->prepare(
        "INSERT INTO positions (latitude, longitude, date, imei)
         VALUES (:latitude, :longitude, :date, :imei)"
    );

    // Liaison des paramètres nommés
    $stmt->bindParam(':latitude',  $latitude);
    $stmt->bindParam(':longitude', $longitude);
    $stmt->bindParam(':date',      $date);
    $stmt->bindParam(':imei',      $imei);

    $stmt->execute();

    echo json_encode(["success" => true, "message" => "Position enregistrée avec succès"]);
} catch (PDOException $e) {
    echo json_encode(["success" => false, "message" => "Erreur : " . $e->getMessage()]);
}
?>
```

### 5.3 `htdocs/map_project/getPosition.php`

```php
<?php
// Paramètres de connexion à la base de données
$host    = "localhost";
$db_name = "map_project";
$username = "root";
$password = "";

try {
    $conn = new PDO("mysql:host=$host;dbname=$db_name", $username, $password);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (PDOException $e) {
    echo json_encode(["success" => false, "message" => "Erreur de connexion : " . $e->getMessage()]);
    die();
}

// Récupération de toutes les positions, triées par date décroissante
try {
    $stmt = $conn->prepare("SELECT * FROM positions ORDER BY date DESC");
    $stmt->execute();

    // Récupération sous forme de tableau associatif
    $positions = $stmt->fetchAll(PDO::FETCH_ASSOC);

    // Réponse JSON structurée
    echo json_encode(["success" => true, "positions" => $positions]);
} catch (PDOException $e) {
    echo json_encode(["success" => false, "message" => "Erreur : " . $e->getMessage()]);
}
?>
```

**Pourquoi PDO ?**

| Avantage | Détail |
|---|---|
| Multi-bases | MySQL, PostgreSQL, SQLite, etc. |
| Requêtes préparées | Protection contre les injections SQL |
| API orientée objet | Plus lisible et maintenable que `mysqli_*` |
| Gestion d'erreurs | Exceptions bien structurées |

---

## 🧪 Étape 6 — Tester l'application

### 6.1 Procédure de test

1. Démarrer **XAMPP** (Apache + MySQL)
2. Vérifier que les fichiers PHP sont dans `C:\xampp\htdocs\map_project\`
3. Connecter l'appareil ou démarrer l'émulateur
4. Lancer l'application depuis Android Studio
5. **Accorder les permissions** de localisation lorsque demandées
6. Attendre une mise à jour GPS (ou simuler depuis l'émulateur)
7. Cliquer sur **"Afficher La Map"** → les marqueurs doivent apparaître

### 6.2 Conseils de débogage

| Outil | Usage |
|---|---|
| **Logcat** (Android Studio) | Surveiller les logs de l'app en temps réel |
| **phpMyAdmin** | Vérifier les insertions dans la table `positions` |
| **Postman** | Tester les API PHP directement avec des requêtes POST |
| **Émulateur → Extended Controls** | Simuler des coordonnées GPS sans bouger |

```
Android Studio → Émulateur → Extended Controls (···) → Location
→ Entrer une latitude/longitude → Send
```

---

## ✅ Bonnes pratiques et optimisations

### Performance

- **Localisation** : utiliser `NETWORK_PROVIDER` si la précision GPS n'est pas critique (moins énergivore). Arrêter les mises à jour en arrière-plan (`onPause` / `onStop`).
- **Carte** : configurer un cache de tuiles OSMDroid, limiter le nombre de marqueurs affichés, implémenter le **clustering** pour les grandes quantités de points.
- **Réseau** : implémenter un cache Volley, activer la compression gzip côté serveur, envisager WebSockets pour le temps réel.

### Sécurité

- Passer à **HTTPS** pour toutes les communications en production
- Implémenter un mécanisme d'authentification (**JWT**, **OAuth 2.0**)
- Valider toutes les entrées côté serveur (ex : latitude entre -90 et 90)
- Stocker les identifiants de BDD dans des variables d'environnement, pas en dur dans le code
- Respecter le **RGPD** : minimiser les données collectées, offrir une option de suppression

### Expérience utilisateur

- Ajouter une **barre de progression** pendant le chargement des données
- Implémenter des **animations** pour les transitions
- Ajouter un **mode sombre**
- Fonctionnalités avancées possibles : recherche de lieux, calcul d'itinéraires, filtres par date

### Cycle de vie (à corriger)

> ⚠️ Les méthodes `onResume()` et `onPause()` pour OSMDroid sont déjà ajoutées dans `GoogleMapActivity.java` ci-dessus. Sans ces méthodes, la carte peut mal se comporter lors des rotations d'écran ou des changements d'activité.

---

## 📁 Structure du projet

```
MapApplication/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/mapapplication/
│   │   │   ├── MainActivity.java          ← Permissions + GPS + Volley POST
│   │   │   └── GoogleMapActivity.java     ← OSMDroid + Markers + Volley GET
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   ├── activity_main.xml      ← Bouton centré
│   │   │   │   └── activity_google_map.xml← MapView plein écran
│   │   │   ├── drawable/
│   │   │   │   └── marker.png             ← Icône du marqueur carte
│   │   │   └── xml/
│   │   │       └── network_security_config.xml ← Autorise HTTP vers 10.0.2.2
│   │   └── AndroidManifest.xml            ← Permissions + déclaration activités
│   └── build.gradle.kts                   ← Dépendances (Volley, OSMDroid...)
│
└── htdocs/map_project/                    ← Backend XAMPP
    ├── createPosition.php                 ← INSERT INTO positions
    └── getPosition.php                    ← SELECT * FROM positions
```

---

## 🏁 Conclusion

Cette application implémente une architecture complète **Android ↔ PHP ↔ MySQL** autour de la géolocalisation. Les concepts clés maîtrisés dans ce lab :

- ✅ Gestion des **permissions Android en runtime** (système deux-temps depuis API 23)
- ✅ Utilisation des **services de localisation** (`LocationManager`, `GPS_PROVIDER`)
- ✅ Intégration d'**OpenStreetMap** avec la librairie OSMDroid
- ✅ Communication client-serveur avec **Volley** (POST et GET asynchrones)
- ✅ Manipulation de données **JSON** (envoi de paramètres, parsing de réponses)
- ✅ Backend **PHP/MySQL** avec PDO et requêtes préparées (sécurité SQL)
- ✅ Architecture applicative complète et extensible

---

## 📚 Références

- [OSMDroid — GitHub](https://github.com/osmdroid/osmdroid)
- [OpenStreetMap](https://www.openstreetmap.org/)
- [Android — LocationManager](https://developer.android.com/reference/android/location/LocationManager)
- [Volley — Documentation](https://google.github.io/volley/)
- [Android — Permissions en runtime](https://developer.android.com/training/permissions/requesting)
- [PDO — Documentation PHP](https://www.php.net/manual/fr/book.pdo.php)

---

*Rapport réalisé dans le cadre du cours Programmation Mobile : Android avec Java — ENSA Marrakech*  
*Zakaria Aouinati — Juin 2025*