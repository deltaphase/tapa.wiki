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

------ end of 2026.09.14

2026.09.15  

testing tapa (test_audio.py):

`from tapa import TAPAPipeline, TAPAConfig

cfg = TAPAConfig(
    strict=True,
)

pipeline = TAPAPipeline(config=cfg)

results = pipeline.run("test_audio.wav")

print(results)`

got errors:

....
 import torchaudio
ModuleNotFoundError: No module named 'torchaudio'
(tapa) ∆ϕ ~ python -c "import torch; print(torch.__version__)"
OMP: Error #15: Initializing libomp.dylib, but found libomp.dylib already initialized.
OMP: Hint This means that multiple copies of the OpenMP runtime have been linked into the program. That is dangerous, since it can degrade performance or cause incorrect results. The best thing to do is to ensure that only a single OpenMP runtime is linked into the process, e.g. by avoiding static linking of the OpenMP runtime in any library. As an unsafe, unsupported, undocumented workaround you can set the environment variable KMP_DUPLICATE_LIB_OK=TRUE to allow the program to continue to execute, but that may cause crashes or silently produce incorrect results. For more information, please see http://openmp.llvm.org/
Abort trap: 6

to fix this problem:

Backup first:
conda env export > tapa_before_pytorch_fix.yml
pip freeze > tapa_before_pytorch_fix.txt

Remove pip PyTorch:
pip uninstall torch

Replace it with the conda-forge stack:
conda install -c conda-forge pytorch=2.11 torchaudio=2.11

after fix torch, try test_audio.py again and it works without error.

Then, create a method to concatenate TextGrids into a log TextGrid file

completed successfully.

