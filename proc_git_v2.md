## Procedimiento

Se crea la feature sobre main:

```bash
git checkout -b feature/EG/PRUEBA/f1 origin/main

git push -u origin feature/EG/PRUEBA/f1
```

Hacemos el desarrollo, commits, etc.

Creamos la release para produccion:

```bash
git checkout -b release/prod/EG/PRUEBA/f1 origin/feature/EG/PRUEBA/f1

git push -u origin release/prod/EG/PRUEBA/f1
```

si hubiera que hacer más commits en `feature/EG/PRUEBA/f1` hay que mergearlos en `release/prod/EG/PRUEBA/f1`.

Para desplegar en QA2, **creamos la release, `release/qa` pero se crea desde la `release/prod`**:

```bash
git checkout -b release/qa/EG/PRUEBA/f1 release/prod/EG/PRUEBA/f1

git push -u origin release/qa/EG/PRUEBA/f1
```

Ya se puede crear la PR de `release/qa/EG/PRUEBA/f1` a `origin/qa`. Si hubiera que hacer nuevos cambios, se modifica `feature/EG/PRUEBA/f1`. se mergean en `release/prod/EG/PRUEBA/f1`, **se crea una nueva rama `release/qa/EG/PRUEBA/f1.1` y se hace la PR contra `origin/qa`


### Mergeo

Si se hacen cambios a posteriori en la `feature`, se llevaran a `release/prod` asi:

```bash
git checkout release/prod/EG/PRUEBA/f1

git merge origin/feature/EG/PRUEBA/f1 -m "simula prep rel prod"
```

NOTA: No sería necesario mergear en `release/qa` porque crearemos una rama nueva con cada PR

