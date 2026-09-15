2026.09.14

On macOS 12.7.6 arm64, installing TAPA initially failed while building
nodejs-wheel-binaries from source with CMake/Ninja.

The issue was resolved by installing the binary distribution first:

pip install --only-binary=:all: nodejs-wheel-binaries

After that:

pip install git+https://github.com/sarmadchandio/tapa.git

Then, install MFA:

conda install -c conda-forge montreal-forced-aligner
mfa model download acoustic english_us_arpa
mfa model download dictionary english_us_arpa
mfa model download dictionary mandarin_taiwan_mfa
mfa model download acoustic mandarin_mfa

mfa model list dictionary
['mandarin_taiwan_mfa', 'english_us_arpa']
mfa model list acoustic
['mandarin_mfa', 'english_us_arpa']

install Chinese tokenization:
pip install spacy-pkuseg dragonmapper hanziconv

testing mfa (validation and align)
mfa validate mfa_test mandarin_taiwan_mfa mandarin_mfa
mfa align mfa_test mandarin_taiwan_mfa mandarin_mfa mfa_output

python -m tapa.environment  
TAPA environment check  
  OK   ffmpeg  ffmpeg version 8.1.2 Copyright (c) 2000-2026 the FFmpeg developers  
  OK   mfa     3.4.2, helpers present  
python -m tapa.environment --vot-backend drvot --drvot-repo ~/Dr.VOT  
TAPA environment check  
  OK   ffmpeg  ffmpeg version 8.1.2 Copyright (c) 2000-2026 the FFmpeg developers  
  OK   mfa     3.4.2, helpers present  
  --  praat   not on PATH  
               fix: apt-get install -y praat  
  OK   sox     /Users/kevinhsu/anaconda3/envs/tapa/bin/sox:      SoX v  
  --  drvot   /Users/kevinhsu/Dr.VOT does not exist  
               fix: python -m tapa.drvot setup /Users/kevinhsu/Dr.VOT  
  note: praat, drvot unavailable — the affected stage will fall back to a cruder method or fail.  
  
completed successfully.

