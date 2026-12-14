---
tab_title: "music · luca göcke"
layout: single
title: "luca göcke"
description: "Music by Luca Göcke (Luca Goecke): albums and singles to listen to and download."
permalink: /music/
---

<style>
  /* --- Album Header --- */
  .album-header {
    display: flex;
    align-items: flex-end;
    margin-top: 1rem;
    margin-bottom: 0.75rem;
  }

  .album-title {
    font-size: 1rem;
    font-weight: 400;
    letter-spacing: 0.15em;
    color: #999;
    text-transform: lowercase;
    margin: 0;
    padding-bottom: 4px;
    white-space: nowrap;
    cursor: pointer;
    transition: color 0.2s ease;
  }

  /* Clicking an album title plays the whole album */
  .album-title:hover {
    color: #111;
  }

  .album-cover {
    width: 0px;
    height: 0px;
    margin-left: 0px;
    opacity: 0;
    object-fit: cover;
    pointer-events: none;
    box-shadow: 0 8px 24px rgba(0,0,0,0.06);
    transition: width 0.5s cubic-bezier(0.25, 1, 0.5, 1),
                height 0.5s cubic-bezier(0.25, 1, 0.5, 1),
                margin-left 0.5s cubic-bezier(0.25, 1, 0.5, 1),
                opacity 0.4s ease 0.1s;
  }

  /* Cover grows with the screen: 140px on phones, up to 260px on wide screens */
  .album-cover.active {
    width: clamp(140px, 20vw, 260px);
    height: clamp(140px, 20vw, 260px);
    margin-left: 2rem;
    opacity: 1;
    pointer-events: auto;
  }

  /* --- Comments --- */
  .album-comment {
    font-size: 0.85rem;
    color: #888;
    line-height: 1.5;
    max-width: 480px;
    margin-top: -0.5rem;
    margin-bottom: 1rem;
  }

  .song-ui-wrapper {
    display: flex;
    flex-direction: column;
    flex-grow: 1;
    gap: 0.4rem;
    justify-content: center;
  }

  .song-comment {
    font-size: 0.8rem;
    color: #999;
    line-height: 1.4;
    margin: 0;
  }

  /* --- Track Styles --- */
  .song-list {
    list-style-type: none;
    padding: 0;
  }

  .song-item {
    display: flex;
    flex-direction: column;
    margin-bottom: 0.5rem;
    min-height: 40px;
    justify-content: center;
  }

  .song-title {
    cursor: pointer;
    font-size: 1.1rem;
    font-weight: 400;
    letter-spacing: 0.02em;
    transition: color 0.2s ease;
    color: #111;
    display: inline-block;
  }

  .song-title:hover {
    color: #888;
  }

  /* Title row: track name with its length beside it */
  .song-row {
    display: flex;
    align-items: baseline;
    gap: 0.75rem;
  }

  .song-length {
    font-size: 0.8rem;
    color: #bbb;
    font-family: monospace;
  }

  .song-details {
    display: none;
    align-items: center;
    gap: 1.5rem;
    margin-top: 1rem;
    opacity: 0;
    transition: opacity 0.3s ease;
    width: 100%;
    max-width: 480px;
  }

  .song-details.active {
    display: flex;
    opacity: 1;
  }

  .cover-art {
    width: 60px;
    height: 60px;
    object-fit: cover;
    background-color: #f5f5f5;
  }

  .custom-player {
    display: flex;
    align-items: center;
    gap: 1rem;
    flex-grow: 1;
  }

  .play-toggle {
    background: none;
    border: none;
    padding: 0;
    font-size: 0.85rem;
    font-family: monospace;
    cursor: pointer;
    color: #111;
    width: 45px;
    text-align: left;
  }

  .progress-bar {
    -webkit-appearance: none;
    appearance: none;
    flex-grow: 1;
    height: 1px;
    background: #d1d1d1;
    cursor: pointer;
    outline: none;
  }

  .progress-bar::-webkit-slider-thumb {
    -webkit-appearance: none;
    width: 4px;
    height: 4px;
    border-radius: 0;
    background: #111;
  }

  .progress-bar::-moz-range-thumb {
    width: 4px;
    height: 4px;
    border-radius: 0;
    background: #111;
    border: none;
  }

  .time-display {
    font-size: 0.8rem;
    color: #999;
    font-family: monospace;
  }

  .download-btn {
    font-size: 0.8rem;
    color: #999;
    text-decoration: none;
    transition: color 0.2s ease;
  }

  .download-btn:hover {
    color: #111;
  }

  /* --- Full-size cover view --- */
  .album-cover.active,
  .cover-art {
    cursor: zoom-in;
  }

  .cover-viewer {
    position: fixed;
    inset: 0;
    z-index: 1000;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(245, 245, 245, 0.96);
    cursor: zoom-out;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s ease;
  }

  .cover-viewer.open {
    opacity: 1;
    pointer-events: auto;
  }

  .cover-viewer img {
    max-width: min(90vw, 900px);
    max-height: 90vh;
    object-fit: contain;
    box-shadow: 0 8px 24px rgba(0,0,0,0.06);
    transform: scale(0.97);
    transition: transform 0.4s cubic-bezier(0.25, 1, 0.5, 1);
  }

  .cover-viewer.open img {
    transform: scale(1);
  }
</style>

{% for group in site.data.albums %}
  <div class="album-section">

    {% if group.title and group.title != "" %}
      {% if group.cover %}
        {% assign album_filename = group.cover %}
      {% else %}
        {% assign album_filename = group.title | remove: " " %}
      {% endif %}

      <div class="album-header">
        <h2 class="album-title" role="button" tabindex="0" title="play album">{{ group.title }}</h2>
        {% assign album_cover_path = "/assets/audio/" | append: album_filename | append: ".jpg" %}
        {% assign album_cover_file = site.static_files | where: "path", album_cover_path | first %}
        {% if album_cover_file %}
          <img src="{{ album_cover_path }}" alt="" class="album-cover" onerror="this.setAttribute('data-error', 'true'); this.style.display='none';">
        {% endif %}
      </div>

      <!-- Album Comment -->
      {% if group.comment %}
        <p class="album-comment">{{ group.comment }}</p>
      {% endif %}

    {% else %}
      <div style="margin-top: 3rem;"></div>
    {% endif %}

    <ul class="song-list">
      {% for track in group.tracks %}

        {% if track.title %}
          {% assign track_title = track.title %}
          {% assign filename = track.file %}
          {% assign track_comment = track.comment %}
        {% else %}
          {% assign track_title = track %}
          {% assign filename = track | remove: " " %}
          {% assign track_comment = nil %}
        {% endif %}

        <li class="song-item">
          <div class="song-row">
            <span class="song-title" role="button" tabindex="0">{{ track_title }}</span>
            <span class="song-length"></span>
          </div>
          <div class="song-details">
            {% assign cover_path = "/assets/audio/" | append: filename | append: ".jpg" %}
            {% assign cover_file = site.static_files | where: "path", cover_path | first %}
            {% if cover_file %}
              <img src="{{ cover_path }}" alt="" class="cover-art" onerror="this.style.display='none'">
            {% endif %}

            <div class="song-ui-wrapper">
              <div class="custom-player">
                <button class="play-toggle">play</button>
                <input type="range" class="progress-bar" value="0" max="100" aria-label="seek">
                <span class="time-display">0:00</span>
                <a href="/assets/audio/{{ filename }}.mp3" download class="download-btn" aria-label="download {{ track_title }}">↓</a>
              </div>
              {% if track_comment %}
                <p class="song-comment">{{ track_comment }}</p>
              {% endif %}
            </div>

          </div>
          <audio preload="metadata">
            <source src="/assets/audio/{{ filename }}.mp3" type="audio/mpeg">
          </audio>
        </li>
      {% endfor %}
    </ul>
  </div>
{% endfor %}

<div class="cover-viewer" aria-hidden="true"><img src="" alt=""></div>

<script>
  const formatTime = (seconds) => {
    if (isNaN(seconds)) return "0:00";
    const m = Math.floor(seconds / 60);
    const s = Math.floor(seconds % 60);
    return `${m}:${s < 10 ? '0' : ''}${s}`;
  };

  const items = document.querySelectorAll('.song-item');
  let activeItem = null;
  // True while an album is playing through from its title; a track that ends then starts the next one
  let albumMode = false;

  items.forEach(item => {
    const title = item.querySelector('.song-title');
    const songDetails = item.querySelector('.song-details');
    const audio = item.querySelector('audio');
    const toggleBtn = item.querySelector('.play-toggle');
    const progressBar = item.querySelector('.progress-bar');
    const timeDisplay = item.querySelector('.time-display');
    const lengthDisplay = item.querySelector('.song-length');

    // Show the track length next to the title once the browser knows it
    const showLength = () => {
      if (isFinite(audio.duration)) lengthDisplay.textContent = formatTime(audio.duration);
    };
    audio.addEventListener('loadedmetadata', showLength);
    showLength();

    title.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        title.click();
      }
    });

    const selectTrack = () => {
      const albumSection = item.closest('.album-section');
      const albumCover = albumSection ? albumSection.querySelector('.album-cover') : null;

      if (activeItem && activeItem !== item) {
        const oldAudio = activeItem.querySelector('audio');
        oldAudio.pause();
        oldAudio.currentTime = 0;
        const oldDetails = activeItem.querySelector('.song-details');
        oldDetails.style.display = 'none';
        oldDetails.classList.remove('active');
        activeItem.querySelector('.play-toggle').textContent = 'play';
        activeItem.querySelector('.progress-bar').value = 0;
        activeItem.querySelector('.time-display').textContent = '0:00';

        const oldAlbumSection = activeItem.closest('.album-section');
        const oldAlbumCover = oldAlbumSection ? oldAlbumSection.querySelector('.album-cover') : null;

        if (oldAlbumCover && oldAlbumCover !== albumCover) {
          oldAlbumCover.classList.remove('active');
        }
      }

      songDetails.style.display = 'flex';
      setTimeout(() => songDetails.classList.add('active'), 10);

      if (albumCover && !albumCover.getAttribute('data-error')) {
        albumCover.classList.add('active');
      }

      if (audio.paused) {
        audio.play().catch(() => {});
        toggleBtn.textContent = 'pause';
      } else {
        audio.pause();
        toggleBtn.textContent = 'play';
      }
      activeItem = item;

      // Show the track on the lock screen / media controls where supported
      if ('mediaSession' in navigator) {
        const albumTitle = albumSection ? albumSection.querySelector('.album-title') : null;
        const coverImg = item.querySelector('.cover-art') || albumCover;
        navigator.mediaSession.metadata = new MediaMetadata({
          title: title.textContent.trim(),
          artist: 'luca göcke',
          album: albumTitle ? albumTitle.textContent.trim() : '',
          artwork: coverImg ? [{ src: coverImg.src }] : []
        });
      }
    };
    item.selectTrack = selectTrack;

    title.addEventListener('click', () => {
      albumMode = false;
      selectTrack();
    });

    toggleBtn.addEventListener('click', () => {
      if (audio.paused) {
        audio.play().catch(() => {});
        toggleBtn.textContent = 'pause';
      } else {
        audio.pause();
        toggleBtn.textContent = 'play';
      }
    });

    audio.addEventListener('timeupdate', () => {
      const percent = (audio.currentTime / audio.duration) * 100;
      progressBar.value = percent || 0;
      timeDisplay.textContent = formatTime(audio.currentTime);
    });

    progressBar.addEventListener('input', (e) => {
      const seekTime = (e.target.value / 100) * audio.duration;
      audio.currentTime = seekTime;
    });

    audio.addEventListener('ended', () => {
      toggleBtn.textContent = 'play';
      progressBar.value = 0;
      timeDisplay.textContent = "0:00";

      // Playing a whole album: move on to the next track
      if (albumMode && activeItem === item) {
        const next = item.nextElementSibling;
        if (next && next.selectTrack) {
          next.selectTrack();
        } else {
          albumMode = false;
        }
      }
    });
  });

  // --- Album titles: click to play the album from the first track ---
  document.querySelectorAll('.album-section').forEach(section => {
    const albumTitle = section.querySelector('.album-title');
    const firstItem = section.querySelector('.song-item');
    if (!albumTitle || !firstItem) return;

    const playAlbum = () => {
      albumMode = true;
      const alreadyPlaying = activeItem === firstItem && !firstItem.querySelector('audio').paused;
      if (!alreadyPlaying) firstItem.selectTrack();
    };

    albumTitle.addEventListener('click', playAlbum);
    albumTitle.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        playAlbum();
      }
    });
  });

  // --- Full-size cover view: click a cover to open it, click or Esc to close ---
  const viewer = document.querySelector('.cover-viewer');
  const viewerImg = viewer.querySelector('img');

  const closeViewer = () => {
    viewer.classList.remove('open');
    viewer.setAttribute('aria-hidden', 'true');
  };

  document.querySelectorAll('.album-cover, .cover-art').forEach(img => {
    img.addEventListener('click', (e) => {
      e.stopPropagation();
      viewerImg.src = img.src;
      viewer.classList.add('open');
      viewer.setAttribute('aria-hidden', 'false');
    });
  });

  viewer.addEventListener('click', closeViewer);
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeViewer();
  });
</script>
