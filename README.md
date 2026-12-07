# Cyber Voxel City: Walk

La versione esplorabile in prima persona di **Cyber Voxel City**, una città digitale fatta di cubi creata in Blender e portata in Unreal Engine 5.
Torri che si perdono nella nebbia viola, cascate di cubi luminosi e un bagliore magenta in fondo alla strada: qui ci si può camminare dentro.

| Render in Blender | Esplorabile in Unreal Engine |
|---|---|
| ![Render Blender](Screenshots/blender-render.png) | ![Scena in Unreal](Screenshots/unreal-strada.png) |

---

## Ispirazione

Progetto di studio ispirato a un'illustrazione di **Rutger van de Steeg**, environment concept artist.

- ArtStation: [artstation.com/rutgervds](https://www.artstation.com/rutgervds)
- Instagram: [@rvtgrr](https://www.instagram.com/rvtgrr/)

L'opera originale e lo stile appartengono all'autore.

---

## Software

- Blender 5.3: modellazione procedurale con Geometry Nodes
- Unreal Engine 5.8.4: template First Person (Blueprint), Lumen, Nanite, nebbia volumetrica
- Git con Git LFS per i file grandi

---

## Dal render alla scena giocabile

### 1. Preparazione in Blender

La scena originale è interamente procedurale. Per renderla percorribile a piedi:

- **Strada piatta:** nel pavimento, i blocchi con |X| < 35 m ricevono un'altezza ridotta (1–1,6 m) tramite un nodo Switch, così il personaggio può salirci sopra (gradini sotto i 45 cm).
- **Suolo:** un piano di 1300 × 1300 m a quota zero chiude i buchi del pavimento.
- **Realize Instances:** aggiunto in fondo a ogni albero di Geometry Nodes, perché la conversione in mesh scarta le istanze.
- **Conversione e trasformazioni:** Object › Convert › Mesh su ogni oggetto, poi Apply Rotation & Scale.
- **Esportazione:** quattro file .fbx separati (Terreno, Torri, Cascate, Fluttuanti), per gestire le collisioni in modo diverso.

### 2. Importazione in Unreal

- Importazione con la pipeline Interchange e **Nanite** attivo su tutte le mesh, per gestire migliaia di cubi senza rallentamenti.
- **Collisioni:**
  - Pavimento, Suolo, Soffitto, Torri: *Use Complex Collision As Simple*, si cammina sulla forma reale dei cubi
  - Cascate e cubi sospesi: nessuna collisione, si attraversano

### 3. Atmosfera

| Elemento | Impostazioni principali |
|---|---|
| Exponential Height Fog | densità 0.01, colore magenta scuro, nebbia volumetrica attiva (view distance 1 km) |
| Rect Light | magenta, 600 × 150 m, in fondo alla strada rivolta verso il giocatore: illumina la nebbia da dietro |
| Directional Light | debole e viola, per dare forma alle torri |
| Post Process Volume | esposizione fissa (EV100 = 0), bloom, aberrazione cromatica, vignettatura |

### 4. Materiali

I materiali procedurali di Blender sono stati ricostruiti con il Material Editor di Unreal, con la stessa logica:

**`M_CuboLuce`**: cubi di vetro luminoso.
- Emissione azzurra modulata dal nodo **Fresnel** (equivalente del Layer Weight di Blender): centro più luminoso, bordi più scuri.
- Con Lumen i cubi illuminano davvero torri e pavimento.

**`M_BloccoScuro`**: superfici scure e lucide con linee luminose.
- **Linee:** posizione nel mondo (X + Y) → Frac → If, per una linea sottile ogni ~7 m.
- **Zone:** Noise sulla posizione nel mondo, per accendere le linee solo su alcune parti delle torri.
- **Solo pareti:** normale della superficie (componente Z), per escludere pavimento e soffitto.

I materiali importati (`Cubo_Luce`, `Blocco_Scuro`) sono Material Instance a cui è stato assegnato come *Parent* il nuovo materiale, così tutte le mesh si aggiornano senza riassegnare nulla.

---

## Comandi

| Tasto | Azione |
|---|---|
| `W` `A` `S` `D` | Movimento |
| Mouse | Guardarsi intorno |
| `Spazio` | Salto |
| `Esc` | Uscita dal gioco |

---

## Come aprire il progetto

1. Installa Git LFS (una volta sola):
   ```
   git lfs install
   ```
2. Clona il repository:
   ```
   git clone https://github.com/diegoaldighieri/Cyber-Voxel-City-Walk.git
   ```
3. Apri `Unreal/CyberVoxelCity/CyberVoxelCity.uproject` con Unreal Engine 5.8.
   La prima apertura richiede qualche minuto per la compilazione degli shader.
4. Premi **Play** dal livello `Citta`.

La scena Blender di partenza si trova in `Blender/Cyber-Voxel-City-Walk.blend`.

---

## Struttura della cartella

```
Cyber-Voxel-City-Walk/
├── Blender/
│   └── Cyber-Voxel-City-Walk.blend
├── Export/                  (file .fbx, esclusi da Git: si rigenerano dal .blend)
├── Screenshots/
├── Unreal/
│   └── CyberVoxelCity/
├── .gitattributes
├── .gitignore
└── README.md
```

---

## Cosa ho imparato

- **Convert to Mesh scarta le istanze** dei Geometry Nodes: serve un Realize Instances prima della conversione.
- **Le collisioni predefinite** create all'importazione sono scatole grandi quanto la mesh intera: per una città va usata la collisione complessa.
- **La Real Time Capture** della Sky Light funziona solo con un cielo nella scena, altrimenti l'illuminazione ambientale diventa nera.
- **L'esposizione automatica** schiarisce le scene notturne: bloccandola (Min = Max EV100) si mantiene l'atmosfera.
- **Su Windows** i file `.gitignore` e `.gitattributes` scaricati possono perdere il punto iniziale e smettere di funzionare.

---

## Prossimi passi

- [ ] Corsa con `Shift` e velocità di camminata adatta alle dimensioni della città
- [ ] Video del percorso con il Sequencer
- [ ] Versione eseguibile per Windows (Package Project)
- [ ] Pannelli di vetro semitrasparenti sulle torri
