# GODEP

Wenn man neue Bibliotheken benutzt - wie graphql siehe Bild 1- müssen diese natürlich auch auf dem Server zur Verfügung stehen, der Heroku das Repository selber baut. Dies wird mithilfe von [godep](http://godoc.org/github.com/tools/godep) realisiert. 

[[/images/godepImport.PNG|alt=Bild1]]

Mit dem Befehl `go get github.com/tools/godep` könnt ihr es bei euch installieren. Dann einfach im Root Directory von eurem Repository `godep save` aufrufe und er erstellt die Dependencies (Godeps-File sowie der Vendor Ordner wird erweitert).

Nun könnt ihr es auf git pushen und Heroku kann es dann auch bauen. Desweiteren müssen die anderen das Repository nicht mit `go get` selbst runterladen, vereinfacht es ein bisschen.


-- sollte der Befehl godep nach dem runterladen nicht funktionieren einfach mal mit '$GOPATH/bin/godep' probieren


Back to [Home](https://github.com/ob-vss-ss18/ppl-customer/wiki)