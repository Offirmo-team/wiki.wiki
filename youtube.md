
## Introduction


## Downloaders

### Installation

Select a fork! https://www.reddit.com/r/youtubedl/
* original 
* forked https://github.com/yt-dlp/yt-dlp/


```bash
brew install ffmpeg

## select a fork
brew install yt-dlp
# brew install yt-dlp/taps/yt-dlp
# brew install youtube-dl
```

### Utilisation

### yt-dlp

Config `~/.config/yt-dlp/config`
```
# https://github.com/yt-dlp/yt-dlp/#configuration

--split-chapters

--format bestaudio[ext=mp3]/bestaudio[ext=m4a]/bestaudio

--output ~/Downloads/ytdl/%(release_date)s-%(id)s-%(title)s.%(ext)s

--output chapter:~/Downloads/ytdl/%(channel)s/[%(id)s]-%(title)s/%(section_title)s.%(ext)s
```

```bash
yt-dlp --verbose https://www.youtube.com/watch?v=rcpWczW32Oo
```

#### youtube-dl
Config
```
# https://github.com/ytdl-org/youtube-dl/blob/master/README.md

--format bestaudio[ext=mp3]/bestaudio[ext=m4a]/bestaudio

-o ~/Documents/%(release_date)s-%(id)s-%(title)s.%(ext)s
```

Command line
```

youtube-dl https://www.youtube.com/watch?v=rcpWczW32Oo -v --list-formats

youtube-dl https://www.youtube.com/watch?v=rcpWczW32Oo -v --extract-audio --embed-thumbnail

## tests

youtube-dl https://www.youtube.com/watch?v=rcpWczW32Oo -s -v --get-id --get-duration --get-filename --get-format --list-formats

 --format mp3

```

#### Trivia
* https://yro.slashdot.org/story/20/11/21/0554250/after-restoring-youtube-dl-github-revamps-its-copyright-takedown-policy
