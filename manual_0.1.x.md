BeeperPlay Manual
=================
> for BeeperPlay version: 0.1.x

## Intro
BeeperPlay is a _toy_ program that enables you to _play simple **music** from your **PC Speaker**_. 

## Usage
* Run the program, and the console user interface will appear:
  - version 0.1.3
    ```
    This is BeeperPlay.
     ->

    ```
  - version 0.1.2
    ```
    input music string.
     kbd: zsxdcvgbhnjmq2w3er5t6y7ui9o0p[=]
     use Space for a pause.
    # 
    ```
  - version 0.1.0 ~ 0.1.1
    ```
    input music string.
    kbd: zsxdcvgbhnjmq2w3er5t6y7ui9o0p[=]
   
    # 
    ```


* Type in _music string_ by choosing characters from _kbd sequence_ to create music sequence.
   - **WARNING** (0.1.0): Since the **input buffer** features only a **limited size** of 256 bytes, _music string_ longer than 255 bytes can trigger **memory access violation** problem. (Issue #1) (**Fixed in 0.1.1**)
   - **NOTE** (0.1.1): Input buffer has been enlarged to 32767 bytes. Extra bytes will be automatically trimmed.
   - Since 0.1.2: You can use **space character** ` ` to **create a pause**. 
   - Since 0.1.3: You can use `-` to create a note **sustain**.
* Press `Enter` key and enjoy your music!
   - **NOTE** since 0.1.3: _Multi-line_ music string is now supported. To end your input, use linebreak and `Control+Z` and `Enter`. (This feature is useful when playing music from one existing file. )

## Keyboard Mapping

### Mapping since 0.1.0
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
* 0.1.1
  - bug fix #1: enlarging input buffer to 32767 bytes and equipped boundary check.
  - bug fix #3: adjusting note duration to 180ms.
* 0.1.2
  - new feature #4: use space character for a pause