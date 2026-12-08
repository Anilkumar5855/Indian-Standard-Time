
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Music World</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #121212;
    color: white;
}

/* Header */

header {
    background: #1e1e1e;
    padding: 20px;
    text-align: center;
    color: #1db954;
}

nav {
    background: #252525;
    padding: 15px;
    text-align: center;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
}

/* Main container */

.container {
    max-width: 1000px;
    margin: auto;
    padding: 25px;
}

h2 {
    margin: 20px 0;
    color: #1db954;
}

/* Search */

.search {
    width: 100%;
    padding: 13px;
    border: none;
    border-radius: 25px;
    margin: 15px 0;
    font-size: 16px;
}

/* Songs */

.song-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
}

.song {
    background: #252525;
    padding: 15px;
    border-radius: 12px;
    text-align: center;
    transition: 0.3s;
}

.song:hover {
    transform: translateY(-5px);
    background: #333;
}

.song img {
    width: 100%;
    height: 150px;
    object-fit: cover;
    border-radius: 10px;
}

.song h3 {
    margin: 12px 0 5px;
}

.song p {
    color: #aaa;
    margin-bottom: 12px;
}

.song button {
    background: #1db954;
    border: none;
    padding: 10px 20px;
    border-radius: 20px;
    cursor: pointer;
    font-weight: bold;
}

/* Player */

.player {
    position: sticky;
    bottom: 0;
    background: #202020;
    padding: 20px;
    text-align: center;
    border-top: 2px solid #1db954;
}

.player h3 {
    color: #1db954;
    margin-bottom: 10px;
}

.controls button {
    background: #1db954;
    border: none;
    padding: 12px 18px;
    margin: 8px;
    border-radius: 50%;
    cursor: pointer;
    font-size: 18px;
}

input[type="range"] {
    width: 80%;
    accent-color: #1db954;
    cursor: pointer;
}

@media(max-width: 600px) {
    nav a {
        margin: 6px;
        font-size: 13px;
    }

    .container {
        padding: 15px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🎵 MUSIC WORLD</h1>
    <p>Your Favourite Music, Anytime!</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#songs">Songs</a>
    <a href="#player">Player</a>
</nav>

<div class="container" id="home">

    <h2>Welcome to Music World 🎧</h2>

    <p>Listen to your favourite music online.</p>

    <input
        type="text"
        class="search"
        id="search"
        placeholder="Search your favourite song..."
        oninput="searchSongs()"
    >

    <h2 id="songs">Popular Songs</h2>

    <div class="song-list" id="songList">

        <div class="song" data-name="Summer">
            <img src="https://images.unsplash.com/photo-1516280440614-37939bbacd81?w=400" alt="Summer music">
            <h3>Summer</h3>
            <p>Artist: Unknown</p>
            <button onclick="playSong(0)">▶ Play</button>
        </div>

        <div class="song" data-name="Relax">
            <img src="https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=400" alt="Relax music">
            <h3>Relax</h3>
            <p>Artist: Unknown</p>
            <button onclick="playSong(1)">▶ Play</button>
        </div>

        <div class="song" data-name="Dream">
            <img src="https://images.unsplash.com/photo-1510915361894-db8b60106cb1?w=400" alt="Dream music">
            <h3>Dream</h3>
            <p>Artist: Unknown</p>
            <button onclick="playSong(2)">▶ Play</button>
        </div>

        <div class="song" data-name="Love">
            <img src="https://images.unsplash.com/photo-1493225457124-a3eb161ffa5f?w=400" alt="Love music">
            <h3>Love</h3>
            <p>Artist: Unknown</p>
            <button onclick="playSong(3)">▶ Play</button>
        </div>

    </div>
</div>

<div class="player" id="player">

    <h3 id="songTitle">Select a Song</h3>

    <div class="controls">

        <button onclick="previousSong()">⏮</button>

        <button onclick="togglePlay()" id="playBtn">▶</button>

        <button onclick="nextSong()">⏭</button>

    </div>

    <p>
        <span id="currentTime">0:00</span>
    </p>

    <input
        type="range"
        id="progress"
        value="0"
        min="0"
        max="100"
    >

    <p>
        <span id="duration">0:00</span>
    </p>

    <br>

    <label>🔊 Volume</label>

    <input
        type="range"
        id="volume"
        min="0"
        max="1"
        step="0.01"
        value="0.7"
    >

    <audio id="audio"></audio>

</div>

<script>

// Song details
const songs = [

    {
        name: "Summer",
        artist: "Unknown",
        file: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"
    },

    {
        name: "Relax",
        artist: "Unknown",
        file: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3"
    },

    {
        name: "Dream",
        artist: "Unknown",
        file: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3"
    },

    {
        name: "Love",
        artist: "Unknown",
        file: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3"
    }

];

let currentSong = 0;

const audio = document.getElementById("audio");

const playBtn = document.getElementById("playBtn");

const progress = document.getElementById("progress");

// Play song
function playSong(index) {

    currentSong = index;

    audio.src = songs[currentSong].file;

    document.getElementById("songTitle").innerText =
        songs[currentSong].name;

    audio.play().then(() => {
        playBtn.innerText = "⏸";
    }).catch(() => {
        alert("Unable to play music. Check your internet connection.");
    });

}

// Play and pause
function togglePlay() {

    if (!audio.src) {
        playSong(currentSong);
        return;
    }

    if (audio.paused) {

        audio.play();
        playBtn.innerText = "⏸";

    } else {

        audio.pause();
        playBtn.innerText = "▶";

    }

}

// Next song
function nextSong() {

    currentSong++;

    if (currentSong >= songs.length) {
        currentSong = 0;
    }

    playSong(currentSong);

}

// Previous song
function previousSong() {

    currentSong--;

    if (currentSong < 0) {
        currentSong = songs.length - 1;
    }

    playSong(currentSong);

}

// Update progress bar
audio.addEventListener("timeupdate", () => {

    if (audio.duration) {

        progress.value =
            (audio.currentTime / audio.duration) * 100;

        document.getElementById("currentTime").innerText =
            formatTime(audio.currentTime);

        document.getElementById("duration").innerText =
            formatTime(audio.duration);

    }

});

// Seek music
progress.addEventListener("input", () => {

    if (audio.duration) {

        audio.currentTime =
            (progress.value / 100) * audio.duration;

    }

});

// Volume control
document.getElementById("volume")
.addEventListener("input", function() {

    audio.volume = this.value;

});

// Format time
function formatTime(seconds) {

    let min = Math.floor(seconds / 60);

    let sec = Math.floor(seconds % 60);

    return min + ":" + String(sec).padStart(2, "0");

}

// Automatically play next song
audio.addEventListener("ended", nextSong);

// Search songs
function searchSongs() {

    let search = document.getElementById("search")
        .value.toLowerCase();

    let songCards = document.querySelectorAll(".song");

    songCards.forEach(song => {

        let name = song.dataset.name.toLowerCase();

        song.style.display =
            name.includes(search) ? "block" : "none";

    });

}

</script>

</body>
</html>
