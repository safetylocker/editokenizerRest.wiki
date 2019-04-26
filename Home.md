# EDI Tokenizer
EDI tokenizer is a REST service designed and developed to be used in EAI platforms to address privacy concerns over personally identifiable information (PII) transferred through electronic messages such as EDIFACT, CSV . 

## Sample Implementation
Implementation of this REST interface is available for evaluation at http://safetylocker.eu:8080/swagger-ui.html#. 

## Where to download
The latest build can be downloaded from https://mymavenrepo.com/repo/IJONP3PuB0bQE6n5lHk1/com/securitybox/ediTokenizerRest/ and run it as a standalone application. 

## How to run
"java -jar ediTokenizerRest-<version>-<date/build#>.jar" 

## Other requirements
Generate a key store and provide a password to keystore file.
keytool -genseckey -alias ignite.master.key -keystore ignite_keystore.jks -storetype PKCS12 -keyalg aes -storepass password -keysize 256

Then create a app.properties files and provide the keystore password.
version=1.0
keystore.password=mypassw0rd

