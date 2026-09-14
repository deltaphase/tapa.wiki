2026.09.14

On macOS 12.7.6 arm64, installing TAPA initially failed while building
nodejs-wheel-binaries from source with CMake/Ninja.

The issue was resolved by installing the binary distribution first:

pip install --only-binary=:all: nodejs-wheel-binaries

After that:

pip install git+https://github.com/sarmadchandio/tapa.git

completed successfully.