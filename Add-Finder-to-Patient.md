um die Spalte finder in die fallenbird Tabelle zu bekommen reicht es nicht aus das Model anzupassen. Hier muss mit herkömmlichen Werkzeug rangegangen werden. 

### PSQL Prompt außerhalb des Containers

```bash
docker exec -it django_fbf_db_1 psql -d db_fbf -U fbf
```

### Anpassen der Datebank

```bash
alter table bird_fallenbird add column finder text;
```

Das sollte es gewesen sein.