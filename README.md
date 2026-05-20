# asteroids

pygame recreation of the classic asteroids arcade game

**controls**:
- `wasd` — move ship
- `space` — shoot

**how it works**:
- asteroids split on hit (large → 2 medium, medium → 2 small)
- collision with any asteroid ends the game

**how to run**:

uv method :
```
uv sync
uv run main.py
```

if you don't have uv:
```
pip install pygame
python3 main.py
```

built with: python, pygame
