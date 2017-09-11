# Kernel Module Monitor (kmm)

Das Kernel Modul *kmm* erlaubt es anderen Kernel Modulen mit dem exportierten Symbol *printm(const char *format, ...)* Nachrichten in eine Queue zu schreiben, welche dann von User Space Applikationen ausgelesen werden kann.

# Trigger

Trigger ist ein parameterisierbares Kernel Modul welches in regelmäßigen Abständen Nachrichten an *kmm* sendet.
Durch das von *kmm* exportierte Symbol *printm(const char *format, ...)* kann Trigger Nachrichten im Monitor eintragen.

# Client Application

Die User Space Client Application kann durch die Standard POSIX Funktion *open()* sich beim *kmm* registrieren und mit *read()* die letzte Nachricht einsehen.  
Mehrere Client Applikationen können sich beim kmm registrieren und immer aktuelle Nachrichten abfragen.  
Wenn mehrere Applikationen sich beim *kmm* registriert haben und Nachrichten abfragen, haben die anderen Applikationen immmer noch die Möglichkeit die für sie ungelesene Nachrichten zu lesen. Es ist also nicht möglich das ein Client einem anderen die Nachrichten "wegschnappt".