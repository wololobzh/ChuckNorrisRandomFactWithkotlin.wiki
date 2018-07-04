# Présentation

Profitons de ce projet pour revoir les diverses balises proposées dans AndroidManifest.xml

# Android Manifeste

## Présentation

## Les balises


***
\<action\>	Ajoute une action à un filtre d'intention.
***
\<activity\>	Déclare un composant d'activité.
***
\<activity-alias\>	Déclare un alias pour une activité.
***
\<application\>	Déclaration de l'application.
***
\<category\>	Ajoute un nom de catégorie à un filtre d'intention.
***
\<compatible-screens\>	Spécifie chaque configuration d'écran avec laquelle l'application est compatible.
***
\<data\>	Ajoute un type de données à un filtre d'intention.
***
\<intent-filter\>	Spécifie les types d'intentions auxquelles une activité, un service ou un BroadcastReceiver peut répondre.
***
\<manifest\>	Balise racine du fichier AndroidManifest.xml.
***
\<permission\>	Déclare une autorisation de sécurité qui peut être utilisée pour limiter l'accès à des composants ou fonctionnalités spécifiques.
***
\<provider\>	Déclare un ContentProvider.
***
\<receiver\>	Declares a broadcast receiver component.
***
\<service\>	Declares a service component.
***
\<supports-gl-texture\>	Declares a single GL texture compression format that the app supports.
***
\<supports-screens\>	Declares the screen sizes your app supports and enables screen compatibility mode for screens larger than what your app supports.
***
\<uses-configuration\>	Indicates specific input features the application requires.
***
\<uses-feature\>	Declares a single hardware or software feature that is used by the application.
***
\<uses-library\>	Specifies a shared library that the application must be linked against.
***
\<uses-permission\>	Specifies a system permission that the user must grant in order for the app to operate correctly.
***
\<uses-permission-sdk-23\>	Specifies that an app wants a particular permission, but only if the app is installed on a device running Android 6.0 (API level 23) or higher.
***
\<uses-sdk\>	Lets you express an application's compatibility with one or more versions of the Android platform, by means of an API level integer.
***

## Exemple simple

<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="fr.acos.chucknorrisrandomfactwithkotlin">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>

Ce manifeste contient :
- Le package de l'application (fr.acos.chucknorrisrandomfactwithkotlin) est défini dans l'attribut package de la balise manifeste.

- L'icône et le nom de l'application sont précisés par les attributs icon et label de la balise application ainsi que le thème utilisé par l'application.

- La description de l'activité principale est défini dans la balise activity :
  - Le nom de la classe qui implémente Activity.
  - Le titre pour l'activité.
- Des filtres sur l'activité :
  - MAIN : indique qu'il s'agit de l'activité principale de l'application.
  - LAUNCHER : indique que cette activité est présente dans le lanceur d'application.
