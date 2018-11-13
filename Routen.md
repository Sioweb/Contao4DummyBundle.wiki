Jeder Pfad nach der Domain, ist eine Route. Contao bietet einige Routen wie z.B. das Install-Tool oder das Backend. Alles andere leitet Contao an sich selbst weiter, um die Inhaltsseiten darzustellen.

Es ist allerdings möglich auch Routen zu schreiben, die nicht als Inhaltsseite gerendert werden soll. Ein Beispiel wäre eine API, mit der euer Modul Daten nach außen geben kann. Wie könnte so eine Route aussehen? domain.tld/dummybundle/api/load

