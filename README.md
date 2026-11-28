# Degrees

Degrees is a Python implementation of the classic "Six Degrees of Separation" problem. Given two people, the program finds the shortest connection between them through movies they have starred in.

For example, if Person A appeared in a movie with Person B, and Person B appeared in another movie with Person C, then Person A and Person C are separated by two degrees.

## How It Works

The project treats the movie database as an undirected graph:

- Each person is a node.
- A shared movie is an edge between two people.
- `shortest_path` uses breadth-first search to find the shortest path.
- `neighbors_for_person` finds all people who starred in movies with a given person.

The breadth-first search guarantees that the first target found is on the shortest path. If no path exists, the program reports that the people are not connected.

## Requirements

- Python 3
- No third-party packages

## Running the Project

From the project directory, run:

```powershell
python degrees/degrees.py
```

By default, the program loads the larger dataset. To use the small dataset instead, pass `small`:

```powershell
python degrees/degrees.py small
```

The program prompts for two names. If a name matches more than one person, it displays the possible matches and asks for the intended person ID.

Example:

```text
Loading data...
Data loaded.
Name: Emma Watson
Name: Jennifer Lawrence
2 degrees of separation.
1: Emma Watson and ... starred in ...
2: ... and Jennifer Lawrence starred in ...
```

## Project Structure

```text
degrees/
  degrees.py      # Main program and breadth-first search implementation
  util.py         # Node and frontier data structures
  small/          # Small people, movies, and stars datasets
  large/          # Large people, movies, and stars datasets
```

Each dataset directory contains:

- `people.csv` - person IDs, names, and birth years
- `movies.csv` - movie IDs, titles, and release years
- `stars.csv` - relationships between people and movies

## Output

For a connected pair, the program prints the number of degrees and each person-to-person movie connection.

For a disconnected pair, it prints:

```text
Not connected.
```
