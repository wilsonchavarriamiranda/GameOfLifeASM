# Game of Life — Assembly + GTK4

Conway's Game of Life implemented in x86 Assembly with a graphical 
interface built in C using GTK4.

## Built with
- x86 Assembly
- C (GTK4 interface)
- GTK4 library

## Requirements
Install GTK4 on Linux:

```bash
sudo apt install libgtk-4-dev
```

## Compilation and execution
```bash
make run
```

## Generating random matrices
A Python script is included to generate random starting matrices:

```bash
python3 generarMatriz.py
```

Use the generated matrix as input to start the Game of Life with a 
random initial state.

## About Conway's Game of Life
A cellular automaton where cells on a grid live or die based on 
simple rules, producing complex emergent patterns from minimal logic.

## Author
- Wilson Chavarría Miranda - C22114