## 1. Create Folder Structure

```
disco-example/
├── fabric.mod.json
├── assets/
│  ├── sounds.json
│  ├── sounds/
│  ├── lang/
│  ├── models/
│  │  └── item/
│  ├── textures/
│  │  └── item/
```

## 2. Create `fabric.mod.json`

```json
{
    "schemaVersion": 1,
    "id": "disco-example",
    "version": "1.0.0",
    "name": "Disco Example",
    "description": "Example Disco add-on",
    "custom": {
        "disco": {
            "discs": [],
            "tables": []
        }
    }
}
```