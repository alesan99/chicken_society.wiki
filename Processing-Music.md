# Compressing Music
The majority of our server load comes from music files.
So, any new music files should be compressed.

I used the following script:
```sh
# Install venv if not already installed
sudo apt update
sudo apt install python3-venv

# Create a virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate

# Now install ffmpeg-normalize
pip install ffmpeg-normalize

mkdir -p ./output

for file in ./input/*.mp3; do
    ffmpeg-normalize "$file" \
        --normalization-type rms \
        -ar 44100 -b:a 128k \
		-c:a libmp3lame \
        -o "./output/$(basename "$file")" \
        -f
done
```