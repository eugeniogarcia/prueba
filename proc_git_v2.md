## Inicio

La feature se crea sobre main:

```bash
git checkout -b feature/EG/PRUEBA/f1 origin/main

git push -u origin feature/EG/PRUEBA/f1
```

Hacemos el desarrollo, commits, etc.

Cuando necesitamos desplegar en qa, tenemos que previamente crear la release de producción (se hace solo una vez). Creamos la release para produccion:

```bash
git checkout -b release/prod/EG/PRUEBA/f1 origin/feature/EG/PRUEBA/f1

git push -u origin release/prod/EG/PRUEBA/f1
```

Notese como se ha creado directamente a partir de `origin/feature/EG/PRUEBA/f1`. Para desplegar en qa hay que crear la rama release qa:

```bash
git checkout -b release/qa/EG/PRUEBA/f1 release/prod/EG/PRUEBA/f1

git push -u origin release/qa/EG/PRUEBA/f1
```

Nótese que hemos **creado `release/qa` desde la `release/prod`**. Desde esta rama se crea la PR para mergear en qa. Si hubiera algún conflicto se resuelve en esta rama (no en la de feature).

## Actualizaciones

Si hubuiera que hacer cambios en la feature, los cambios los haríamos en `feature/EG/PRUEBA/f1`, y de ahi se llevarían a `release/prod`:

```bash
git checkout release/prod/EG/PRUEBA/f1

git merge origin/feature/EG/PRUEBA/f1 -m "simula prep rel prod"
```

y se crearían la rama `release/qa` (recordar que esta rama se elimina con cada PR a qa, así que la que usamos para el despliegue anterior ya no existirá):

```bash
git checkout -b release/qa/EG/PRUEBA/f1.1 release/prod/EG/PRUEBA/f1

git push -u origin release/qa/EG/PRUEBA/f1.1
```

Desde esta rama se crea la PR para mergear en qa. Si hubiera algún conflicto se resuelve en esta rama (no en la de feature).
