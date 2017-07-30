BeeperPlay Manual
=================
> for BeeperPlay version: 0.1.x

## Intro
BeeperPlay is a _toy_ program that enables you to _play simple **music** from your **PC Speaker**_. 

## Usage
* Run the program, and the console user interface will appear:
```
input music string.
kbd: zsxdcvgbhnjmq2w3er5t6y7ui9o0p[=]

#
```

* Type in _music string_ by choosing characters from _kbd sequence_ to create music sequence.
   - **WARNING**: Since the **input buffer** features only a **limited size** of 256 bytes, _music string_ longer than 255 bytes can trigger **memory access violation** problem. Will be fixed in v1. (Issue #1)

* Press `Enter` key and enjoy your music!

## Keyboard Mapping
```
|===============|===============|===========|
|  s d   g h j  |  2 3   5 6 7  |  9 0   =  |
| z x c v b n m | q w e r t y u | i o p [ ] |
|===============|===============|===========|
| 1 2 3 4 5 6 7 | 1 2 3 4 5 6 7 | 1 2 3 4 5 |
|        (numbered musical notation)        |
```

## Update Notes
* 0.1.0
  - porting into GitHub
