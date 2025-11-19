# WS5 Movie API

This is a simple Node.js + Express + MongoDB REST API for movies. 
It supports full CRUD operations: Create, Read, Update and Delete.

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/SiniHarjula/ws5-movie-api.git
cd ws5-movie-api
npm install
```

### 2. Create .env file in the project root
Add your MongoDB connection string to the .env file
```bash
MONGODB_URI=your-string-here
```
### 3. Start the API
```bash
npm start
```
The API will run at:
```bash
http://localhost:3000
```

## Examples with postman 
### Creating a movie (POST /api/movies)
<img width="557" height="331" alt="Create" src="https://github.com/user-attachments/assets/d5d20d48-53ea-45cd-ae20-f7abce819bd4" />

### Getting all movies (GET /api/movies)
<img width="554" height="400" alt="All_movies" src="https://github.com/user-attachments/assets/9b9ce08d-1d4b-4c17-8e1d-b0700a955588" />

### Getting a movie by id (GET /api/movies/:id)
<img width="563" height="274" alt="movie_by_id" src="https://github.com/user-attachments/assets/de7bd019-de50-413c-9397-336a34588cc1" />

### Editing a movie by id (PUT /api/movies/:id)
<img width="559" height="339" alt="editing_movie" src="https://github.com/user-attachments/assets/281ac011-dc44-4349-8334-5a4217a2fa41" />

### Deleting a movie by id (DELETE /api/movies/:id)
<img width="565" height="255" alt="Picture5" src="https://github.com/user-attachments/assets/c2ee9d3c-abc3-4e77-85d1-5e4eedc45ebb" />



