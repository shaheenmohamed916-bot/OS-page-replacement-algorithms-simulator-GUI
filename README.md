# OS Page Replacement Algorithms Simulator

A desktop GUI simulator for classic operating-system page replacement
algorithms, built with Python and Tkinter.

Enter a page reference string and a number of frames (1–7), then step
through the simulation one page at a time — or compare all three
algorithms at once.

## Algorithms

- **FIFO** — First In, First Out: replace the page that has been in memory longest.
- **LRU** — Least Recently Used: replace the page that has not been used for the longest time.
- **Optimal** — replace the page that will not be used for the longest time in the future.

## Features

- Step-by-step simulation with **Next** / **Prev** controls
- Visual frame grid showing page faults, hits, and the replaced (victim) page
- Live comparison table for all three algorithms: faults, hits, and their percentages
- Input validation for the reference string and frame count (1–7)

## Example

Reference string (the built-in default), with 3 frames:

```text
7,0,1,2,0,3,0,4,2,3,0,3,0,3,2,1,2,0,1,7,0,1
```

| Algorithm | Page faults | Hits |
|-----------|------------:|-----:|
| FIFO      | 15          | 7    |
| LRU       | 12          | 10   |
| Optimal   | 9           | 13   |

## Requirements

- Python 3
- Tkinter (included with most Python installations)
- Pillow

```bash
pip install Pillow
```

## Run

```bash
python Shaheen.py
```

> Note: the simulator looks for an optional background image
> (`IMG-20240709-WA0017.jpg`) next to the script. If it is not found,
> the simulator still runs without a background.
