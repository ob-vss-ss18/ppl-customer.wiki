# Datenbank Zugriff

Die Verwendete Datenbank wird über "mLab" gehostet unter der addresse: https://mlab.com/databases/ppl-customer
Falls jemand direkten Zugriff auf die Datenbank braucht meldet euch bei mir (heunke@hm.edu)

Zugriff auf die Datenbank selbst geht über folgenden Uri:  
`mongodb://<dbuser>:<dbpassword>@ds255309.mlab.com:55309/ppl-customer`

Hierfür sind zwei User angelegt.  
`"guest", mit Passwort: j4BXvdxgt9rZE5P6`  
dieser hat nur read-only rechte auf die Datenbank. Kann also für schnelle tests verwendet werden.
  
`"admin", Passwort über Umgebungsvariable  `  
Passwort des admin Accounts liegt unter heroku/settings/Config Variables/DB_ADMIN_PASSWORD ab. Falls lokal etwas mit admin rechten getestet werden muss könnt ihr unter Windows eine Umgebungsvariable "DB_ADMIN_PASSWORD" mit dem in Heroku zu finden Passworts anlegen. Das Passwort sollte **nicht** in den Sourcecode geschrieben werden und falls benötigt immer über os.Getenv("DB_ADMIN_PASSWORD") direkt abgefragt werden.


# Verwendung der Datenbank

Um die Datenbank Sinnvoll zu verwendet werden zwei tools benötigt:

**mgo**

docu: https://gopkg.in/mgo.v2

Baut Kontakt zur Datenbank auf und kümmert sich um requests.

**mgo/bson**

docu: https://gopkg.in/mgo.v2/bson

Zusätzliches Hillfstool mit dem es erleichtert wird queries für die Datenbank zu schreiben

# Code Beispiel
Für eine Code Beispiel zur Verwendung von MongoDB siehe:  
https://github.com/ob-vss-ss18/ppl-customer/blob/MongoDB/helloDatabase.go