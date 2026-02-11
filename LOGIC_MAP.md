# SPT3G_CUTTER - Logic Flow Map

## Entry Point
```
bin/spt3g_cutter (CLI script)
    └─> imports spt3g_cutter.makethumbslib
    └─> calls makethumbslib.cmdline() → parses args
    └─> calls makethumbslib.run(args) → main orchestrator
```

---

## Phase 1: Parse Arguments & Read Input
```
makethumbslib.cmdline()
    ├─ Reads optional YAML config file (--configfile)
    ├─ Parses CLI arguments (date_start, date_end, bands, filetypes, inputList, outdir, etc)
    └─ Returns args object

makethumbslib.run(args)
    ├─ Read input CSV file
    │   └─ df = pandas.read_csv(args.inputList)
    │   └─ Extract: RA, DEC, XSIZE, YSIZE, OBJID (optional)
    │   └─ Store as: args.ra, args.dec, xsize, ysize, args.objID
    │
    └─ Set up logging & multiprocessing (if NP > 1)
```

---

## Phase 2: Query Database for Files
```
fitsfinder.get_query(tablename, bands, filetypes, date_start, date_end, yearly)
    ├─ Build SQL SELECT statement template:
    │   SELECT ID, FILEPATH || '/' || FILENAME as FILE, BAND, DATE_BEG, FIELD
    │   FROM {tablename}
    │
    ├─ Add WHERE filters:
    │   ├─ BAND in ('90GHz', '150GHz', '220GHz')        [if bands provided]
    │   ├─ FILETYPE in ('PSTH', 'FLTD', 'CFLTD')        [if filetypes provided]
    │   └─ DATE_BEG between 'start_date' and 'end_date' [if both dates provided]
    │       OR OBS_ID in ('yearly_id_1', 'yearly_id_2') [if yearly tags provided]
    │
    └─ Return full SQL query string

fitsfinder.connect_db(dbname)
    └─ Open read-only SQLite connection

makethumbslib.run() continues:
    ├─ dbhandle = fitsfinder.connect_db(args.dbname)
    ├─ query = fitsfinder.get_query(...)
    ├─ rec = pd.read_sql_query(query, dbhandle)    [Execute query]
    ├─ args.files = rec['FILE'].tolist()            [Extract file paths]
    └─ Nfiles = len(args.files)
```

---

## Phase 3: Loop Over Files & Cut Thumbnails
```
makethumbslib.run() continues:
    For each file in args.files:
        
        ├─ Pass to cutterlib.fitscutter():
        │   Args:
        │   - filename (full path to FITS file)
        │   - args.ra, args.dec (all positions from CSV)
        │   - xsize, ysize (dimensions)
        │   - objID (object identifiers)
        │   - outdir, prefix, etc.
        │
        └─ If multiprocessing (NP > 1):
            └─ p.apply_async(cutterlib.fitscutter, args=ar, kwds=kw)
               [queue job to process pool]
            
           Else (NP == 1):
            └─ names, pos, lc = cutterlib.fitscutter(...)
               [run synchronously]
               └─ Update results dicts:
                   - cutout_names (files created)
                   - rejected_names (positions outside bounds)
                   - lightcurve (time-series data)
```

---

## Phase 4: Core Cutout Logic (cutterlib.fitscutter)
```
cutterlib.fitscutter(filename, ra, dec, cutout_names, rejected_names, lightcurve, ...)

├─ 1. Load FITS file metadata
│   ├─ Get SCI (science) and WGT (weight) HDU extensions
│   ├─ Extract NAXIS1, NAXIS2 (image dimensions)
│   ├─ Extract header info: BAND, OBS_ID, FILETYPE, DATE_BEG, FIELD
│   └─ Get pixel scale from CD matrix
│
├─ 2. For each position (RA, DEC):
│   │
│   ├─ Check if in uniform coverage (if --get_uniform_coverage)
│   │
│   ├─ Convert RA/DEC to pixel coordinates (x0, y0) using WCS
│   │
│   ├─ Calculate cutout region:
│   │   - dx = (xsize * 60 arcsec/arcmin / pixel_scale) / 2
│   │   - dy = (ysize * 60 arcsec/arcmin / pixel_scale) / 2
│   │   - x1, x2 = x0-dx, x0+dx
│   │   - y1, y2 = y0-dy, y0+dy
│   │
│   ├─ Validate bounds:
│   │   └─ if (x0, y0) or (x1:x2, y1:y2) outside image → REJECT
│   │
│   ├─ Extract data:
│   │   ├─ im_section[SCI] = ifits[HDU_SCI][y1:y2, x1:x2]
│   │   ├─ im_section[WGT] = ifits[HDU_WGT][y1:y2, x1:x2]
│   │   └─ (optionally extract lightcurve pixel values)
│   │
│   ├─ Update WCS header:
│   │   └─ h_section = update_wcs_matrix(header, x1, y1)
│   │       [recalc CRPIX, CRVAL for new center]
│   │
│   └─ Write output FITS file:
│       ├─ outname = get_thumbFitsName(ra, dec, band, obsid, ...)
│       │   Format: {outdir}/{objID}/{objID}_{band}_{obsid}_{type}.fits
│       ├─ Create output directory
│       └─ ofits.write(im_section[SCI], extname='SCI', header=h_section[SCI])
│           ofits.write(im_section[WGT], extname='WGT', header=h_section[WGT])
│
└─ 3. Return results:
    ├─ cutout_names[filename] = [list of output files created]
    ├─ rejected_names[filename] = [list of objIDs outside bounds]
    └─ lightcurve[lcID] = {objID: [...], flux_SCI: [...], flux_WGT: [...], ...}
```

---

## Phase 5: Post-Processing (if --get_lightcurve)
```
makethumbslib.run() continues after all files processed:

├─ Reorganize lightcurve by BAND and FILETYPE
│   └─ cutterlib.get_obs_dictionary(lightcurve)
│       └─ obs_dict[BAND][FILETYPE] = [list of obs IDs]
│
├─ For each BAND and FILETYPE combination:
│   └─ cutterlib.repack_lightcurve_band_filetype(...)
│       ├─ Aggregate flux measurements per objID
│       ├─ Convert dates to MJD
│       └─ cutterlib.write_lightcurve_band_filetype(...)
│           └─ Create FITS binary table with variable-length columns:
│               - id (object identifier)
│               - dates_ave (MJD timestamps)
│               - flux_SCI (flux measurements)
│               - flux_WGT (weight values)
│               - obsids (observation IDs)
```

---

## Phase 6: Write Manifest & Cleanup
```
makethumbslib.run() final steps:

├─ cutterlib.capture_job_metadata(args)
│   └─ Collect: input_positions, cutout_files, rejected_names, size_on_disk
│
├─ cutterlib.write_manifest(args)
│   └─ Create {outdir}/manifest.json with all metadata:
│       ├─ Command-line arguments
│       ├─ List of output files
│       ├─ Rejected positions
│       ├─ Job metadata (ID, output directory)
│       └─ Timing info
│
└─ Log memory usage and total elapsed time
```

---

## Data Flow Summary

```
Input CSV                   SQL Database
    ↓                            ↓
RA, DEC, XSIZE,YSIZE   +   File paths filtered by
OBJID (optional)              date/band/filetype
    ↓                            ↓
    └────────────┬────────────┘
                 ↓
        fitscutter() per file
                 ↓
        ┌────────┴────────┐
        ↓                 ↓
    Thumbnail        Rejected
    FITS files       Positions
        ↓                 ↓
        └────────────┬────────────┘
                     ↓
         (Optional) Lightcurve
          FITS tables per band
                     ↓
           manifest.json
```

---

## Key Configuration Points

| Parameter | Purpose | Example |
|-----------|---------|---------|
| `--inputList` | CSV with RA, DEC, XSIZE, YSIZE | `positions.csv` |
| `--dbname` | SQLite file with FITS metadata | `/data/spt3g.db` |
| `--date_start`, `--date_end` | Time range to query | `2020-01-01`, `2020-06-30` |
| `--bands` | Frequency bands to include | `90GHz 150GHz 220GHz` |
| `--filetypes` | Data products | `PSTH FLTD CFLTD` |
| `--outdir` | Where to write outputs | `./cutouts` |
| `--np` | Number of processes | `16` |
| `--get_lightcurve` | Extract time-series | `true/false` |
| `--get_uniform_coverage` | Filter positions in field | `true/false` |
