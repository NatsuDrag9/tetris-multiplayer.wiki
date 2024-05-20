Welcome to the tetris-multiplayer wiki!

# Introduction

This page serves as a comprehensive guide for understanding the structure and gameplay of Tetris Multiplayer, a dynamic take on the classic Tetris game designed for both single and multiplayer experiences. Built using React, TypeScript, Express and Websockets, this game not only allows you to challenge yourself but also to compete against friends in real-time. Here, you'll find detailed documentation on the game's architecture, user interface, and more, helping both players and developers navigate and enjoy the game to its fullest.

# Frontend UI Flow

## Overview

The frontend of Tetris Multiplayer is based on 1980-90s game theme. Below, we detail the UI flow that guides the player from the home screen through the game settings to actual gameplay.

### Home Screen

**Single Player**: Select this mode to play solo. Upon selection, you are taken directly to the game area where randomly generated Tetrominoes fall. You can view game-related information such as score and level in the adjacent Game Info panel.

**Multi Player**: This option is for those who want to engage in a game with friends or random opponents. Selecting this takes you to a lobby (an intermediate screen) displaying instructions for subsequent steps. Here, the player is allowed to select a tetromino for each turn.

### Multiplayer Lobby

- **Generate Code**: In multiplayer mode, **Player One** can generate a unique game code that they can share with **Player Two**. This code is used by both players to create and join a game room.

- **Enter Friend's Code**: **Player Two** uses this option to input the game code received from **Player One**. Once the code is entered, they are directed to the same game session to compete against each other.

### Game Area

A common component used in both Single and Multiplayer screens. It is divided into two parts - the central part of the Tetris gameplay screen where Tetrominoes fall and an adjacent panel displaying real-time information relevant to the current game, such as current score, level, and the rows cleared.
<br >

<img src="./assets/Frontend_UI_Flow.jpg" alt="Frontend-ui-flow">
