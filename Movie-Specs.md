```
class Movie:
	movie.name: str
	movie.url: str
	movie.suggester_name: User (or str?)
	movie.rating: float

        def arg_is_url()


class MovieNight:
	m_movies_watched: List<Movie>
	m_movies_to_watch: Queue<User -> Movie[]>
        m_shelf: dict
	
	def add_movie_personal(movie_name_or_url: str)
	def remove_movie_personal(movie_name_or_url: str)
	def start_voting(movie_name_or_url: str)
	def pick_movie(user, movie_name_or_url: str)
        def have_we_watched(movie_name_or_url: str)
        def add_already_watched(movie_name_or_url: str, score: float, date: str, user)
        def remove_already_watched(movie_name_or_url: str)

        def update_leaderboard(movie: Movie)
        def update_genre(genre: str)
```

Movie Night-specific Commands:
```
!addmovie <movie name> : adds movie to personal list
!remove-movie <movie name or url> : removes movie from personal list
!start-voting <movie> : join vc and play music, start 1m timer, delete all messages as they come in, at end disconnect, calculate score and update leaderboard
!pickmovie <user> <movie name or url> : make queue<(person_@, Movie[])>, search map for key, find Movie and remove, move tuple back to end of queue
!did-we-watch-it? <movie name or url> : lists score, date, user suggested
!add-already-watched <movie name or url> <score> <date> <user>  (Admin only)
!remove-already-watched <movie name or url> (Admin only)
```
Generic Commands:
```
!get-movie-info <movie name or url>
```