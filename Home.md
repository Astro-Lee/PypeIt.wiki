```bash
pypeit_obslog ljt_yfosc -r . > log.txt
```

```bash
pypeit_setup -s ljt_yfosc -r . -c all
```

```bash
run_pypeit ljt_yfosc_A/ljt_yfosc_A.pypeit -o -s
```

```bash
pypeit_identify Arc_A_0_DET01.fits Slits_A_0_DET01.fits.gz --wmin 4000 --wmax 8000 --sigdetect 20.0 --linear --fwhm 9.0 --pixtol 5.0 --rmstol 10.0
```

```bash
pypeit_sensfunc Science/spec1d_ljg2m401-yf01-20260206-0187-e00-Feige34_YFOSC_20260206T174308.610.fits -o Science/ljt_feige34_sens.fits
```

```bash
# in Science
pypeit_flux_calib flux_cal
```

```bash
# Science/flux_cal
flux read
    filename | sensfile
    spec1d_ljg2m401-yf01-20260206-0187-e00-Feige34_YFOSC_20260206T174308.610.fits | ljt_feige34_sens.fits
    spec1d_ljg2m401-yf01-20260206-0201-e00-J0730_YFOSC_20260206T175939.039.fits   | 
    spec1d_ljg2m401-yf01-20260206-0220-e00-2026cex_YFOSC_20260206T185849.146.fits | 
flux end 
```

```python
from pypeit import specobjs
import pandas as pd

sobjs = specobjs.SpecObjs.from_fitsfile('spec1d_xxx.fits')

spec = sobjs[0]

wave = spec.OPT_WAVE
flux = spec.OPT_FLAM

pd.DataFrame({'wave': wave, 'flux': flux*1e-17}).to_csv('spec1d_xxx.csv', index=False)
```