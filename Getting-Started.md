First and foremost, `ytdl-sub` is a command-line tool. There is some prerequisites and a small learning curve before you can use it to its full potential.

## Prerequisites
- Have a hosted media player/server
- Understand how media players/servers scrape local files
  - NFO files for Kodi/Jellyfin videos
  - Audio file metadata (id3v2.4, ogg, flac, etc)
- Comfortable using the command-line, can use `nano` or `vim` to edit config files
- Can run a Docker image and access its container's console
- Not required, but is useful to know how ytdl(p) works

## Installation
Installing `ytdl-sub` via docker is the recommended way because:
- You can easily create a cron job to automatically download new videos from YouTube channels, playlists, SoundCloud artists, etc
- Handles installing all dependencies (Python 3.10+, ffmpeg, etc)
- Can easily update `ytdl-sub` to get bug fixes and new features

### Docker Compose
```yaml
services:
  ytdl-sub:
    image: ghcr.io/jmbannon/ytdl-sub:latest
    container_name: ytdl-sub
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/Los_Angeles
    volumes:
      - <path/to/ytdl-sub/config>:/config
      - <path/to/tv_shows>:/tv_shows # optional
      - <path/to/movies>:/movies # optional
      - <path/to/music_videos>:/music_videos # optional
      - <path/to/music>:/music # optional
    restart: unless-stopped
```
### Docker CLI
```commandline
docker run -d \
    --name=ytdl-sub \
    -e PUID=1000 \
    -e PGID=1000 \
    -e TZ=America/Los_Angeles \
    -v <path/to/ytdl-sub/config>:/config \
    -v <OPTIONAL/path/to/tv_shows>:/tv_shows \
    -v <OPTIONAL/path/to/movies>:/movies \
    -v <OPTIONAL/path/to/music_videos>:/music_videos \
    -v <OPTIONAL/path/to/music>:/music \
    --restart unless-stopped \
    ghcr.io/jmbannon/ytdl-sub:latest
```

## Accessing the command-line
Once your `ytdl-sub` container is running, access its console using the following command:
```commmandline
docker exec -u abc -it ytdl-sub /bin/bash
```

`abc` is the name of the user created in the container with the `PUID`/`GUID`  permissions. Exclude the `-u abc` portion of the command if you want to access the console as `root`.

### Improving the console experience
When you first enter the console, you will notice you arrive in the root directory. Also, when you `ls`, there are no colors! Let's fix both of these issues by creating `/config/.bashrc`:

```commandline
# Enter /config directory when logging in/
cd

# Add colors to ls
alias ls='ls --color=auto'
```
