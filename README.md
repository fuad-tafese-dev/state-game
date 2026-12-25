# U.S. State Game

This is a small Python game I built while learning Turtle and Pandas. It shows a blank map of the United States and asks me to name the states one by one. When I guess correctly, the state name is written on the map in the right place.

The state names and their map coordinates come from `50_states.csv`. If I type "Exit", the game saves the states I missed into `states_to_learn.csv`, so I can study them later. I liked that part — it turned the game into a small learning tool.

I have a similar version in another repo; this one splits the drawing into `screen.py` and `player_pen.py`, which helped me practice organizing code into modules.

## How to run it

You need Python:

```
pip install -r requirements.txt
python app.py
```

Keep `50_states.csv` and `blank_states_img.gif` in the same folder as `app.py`.

Fuad Tafese — github.com/fuad-tafese-dev
