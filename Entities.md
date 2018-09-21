Entities müssen auf jeden Fall im Verzeichnis `/src/Entity` gespeichert werden. Dadurch ist gewährleistet, dass die Entity später automatisch von Doctrine erkannt wird. Damit dein Modul zuverlässig funktioniert, musst du Doctrine in deiner composer.json hinterlegen.

```
    "require": {
        "doctrine/orm": "^2.6",
        "doctrine/doctrine-bundle": "^1.6",
        "doctrine/doctrine-cache-bundle": "^1.2",
        "doctrine/data-fixtures": "1.0.*",
        "doctrine/dbal": "~2.4"
    },
```