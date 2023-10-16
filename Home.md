Welcome to the MeloZither wiki!

# Guzheng

Guzheng is a Chinese plucked zither. It has 21 strings with pentatonic scale in D Major key.

To use a Guzheng, you must have a Book and Quill or Written Book in your hand where it is written a formatted Music Sheet. Book with multiple pages will be combined.

## Obtaining

### Crafting
<img src="https://cdn.discordapp.com/attachments/906426061657604131/1163373741733056642/image.png">

## Sheet Formatting

| Note | Character | Note | Character | Note   | Character |
| ---- | --------- | ---- | --------- | ------ | --------- |
| D2   | x         | D4   | h         | D6     | i         |
| E2   | c         | E4   | j         | silent | space     |
| F#2  | v         | F#4  | k         |        |           |
| A2   | b         | A4   | l         |        |           |
| B2   | n         | B4   | ;         |        |           |
| D3   | a         | D5   | e         |        |           |
| E3   | s         | E5   | r         |        |           |
| F#3  | d         | F#5  | t         |        |           |
| A3   | f         | A5   | y         |        |           |
| B3   | g         | B5   | u         |        |           |

## Changing Note Length

To change period, use <#> where # is how many ticks until the next note is played. Note that this does not necessarily correspond to BPM. This only changes the wait in between notes. The number can be more than 9 but cannot be less than 1.

#### Example

```
<4>cnbn
```
The `<4>` will set the wait between notes to be 4 ticks therefore playing each notes with 4 ticks interval.

## Chords

To play a chord, use [###...] where each # is a note.

#### Example

```
<6>[;kg][;g]<4>[lf]
```
The `[;kg]` means play notes `;`, `k`, and `g` at the same time.

## Bends

While Guzheng doesn't have G and C# key, you can add ^ before F# and B note to bend/slide it to G and C# note.

```
<4>^vnvn
```
The `^v` will play G2 note.

## Example Song (Default Script)
```
<8>[la]kj [ls]kj [la]k[js]g[hd]j[kd] [la]kj [ls]kj [la]k[js] [kd]   [fb]g[ha]j[ld]kl [ls]kl [la];[;s]e[;d]lk [la]kj [ls]kj [la]k[js]g[hd]j[ha]
```