# Custom Music Assistant Server with RTL-SDR Radio Provider
# This image extends the official MA server and adds our custom provider

ARG MA_VERSION=stable
FROM ghcr.io/music-assistant/server:${MA_VERSION}

# Copy the provider into whichever Python version the base image uses
COPY rtlsdr_radio /tmp/rtlsdr_radio
RUN DEST="$(/app/venv/bin/python -c 'import music_assistant,os;print(os.path.dirname(music_assistant.__file__))')/providers/rtlsdr_radio" \
    && cp -r /tmp/rtlsdr_radio "$DEST" \
    && chmod -R 755 "$DEST"

# The base image already sets the entrypoint and command
