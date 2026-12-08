# Firebase and secret scanning

The versioned Android Firebase configuration identifies the client project. Keep service-account keys and backend credentials in a protected store. The Gitleaks exception applies to the Firebase client key field in `app/google-services.json`.

Review API restrictions and Android application restrictions in Google Cloud for the actual release package and signing certificates. Verify deployed Firebase Security Rules for any enabled Firestore, Realtime Database or Storage resources using the Firebase console.

Install the optional local secret scan with `pre-commit install` after installing pre-commit and Go. The hook scans staged changes with Gitleaks and redacts its output.
