
## Fundamental Frequency

In normal music theory, in human culture, the note A is

$$440 Hz$$

and humans use this as a reference point to create other pitches.
Astralica does the similar thing :
pick a frequency and let it be the default fundamental frequency.

Keep in mind that the fundamental frequency can be changed when specific,
otherwise the default value is :

$$
\begin{align*}
& 256~oscilations ~~\div~~ 1~Kona~Second \\
&= 256~oscilations ~~\div~~ 3.~0237~6084~4852~9519 ~Kona~Second \\
&= 84.~6627~8027~1053~32 ~Hz
\end{align*}
$$

In Astralica, we call this /Hækios-Taxi-Tæga-Ni/ > /HætaTæni/
which can be translated to "Sound-pitch-Name-1st"

In human music theory,
82.41Hz is the note E and 87.31 Hz is the note F and the fundamental frequency /Hætani/ which is 84.66278027105332 Hz falls in between that range (closer to note E)

|                                                   |                                          |     |                                                     |     |                                                                                  |                                 |                                                |
| ------------------------------------------------- | ---------------------------------------- | --- | --------------------------------------------------- | --- | -------------------------------------------------------------------------------- | ------------------------------- | ---------------------------------------------- |
| ![[Haekios - thin.png\|40]]![[Taxi-thin.png\|40]] | ![[Taega.png\|40]]<br>![[pfr_1.png\|40]] |     | ![[empty_128.png\|20]]<br>![[equ_01-equal.png\|40]] |     | ![[empty_128.png\|20]]<br>![[pfr_1.png\|40]]![[pfr_0.png\|40]]![[pfr_0.png\|40]] | ![[opr_11-muldiv_thin.png\|40]] | ![[Klari_Square.png\|40]]<br>![[Taxi.png\|40]] |

/Hætatæni Kiamasæni Ninono Klaruta/
*"Fundamental Frequency is 0x100 Hz"*

---



## Pitch Interval

|                                                   |                                                |                                                            |
| ------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------- |
| ![[Haekios - thin.png\|50]]![[Taxi-thin.png\|50]] | ![[Kaxi.png\|50]]<br>![[Klari_Square.png\|50]] | ![[Taega.png\|50]]<br>![[AstralicaSlots_Number-1.png\|50]] |

/HækiosTaxi - KaxiKlari - Tæga **(Slot:Factor)**/
where slot 1 is the factor

>[!tip]
>the part /HækiosTaxi - KaKla/ can be interpreted as "the Logarithmic Distance for HækiosFrequency"

given 2 pitches $A$ and $B$
and assume :
$$
\begin{align*}
B = f A
\end{align*}
$$
this means that based on different $f$, these 2 pitches will have different relationships,
and we can use logarithmic distance

these are the note intervals

| f   | English     | Astralica           |
| --- | ----------- | ------------------- |
| 2   | Octave      | /Hæta-Kakla-TægaNæ/ |
| 3   | Perfect 5th | /Hæta-Kakla-TægaNa/ |
| 5   | Major 3rd   | /Hæta-Kakla-TægaLi/ |
| 7   | (null)      | /Hæta-Kakla-TægaLa/ |
| 11  | (null)      | /Hæta-Kakla-TægaDa/ |

>[!note] back at mah days
>before 20260917, an octave is called /Hækios - Taxi - KosraNi - Kiamasæni - Kaxi - Klari/ > /Hæta-Makla/


---

## Pitch Selection

here is the PROPER WAY to say/write it :

|                                                   |                                                                                    |                                                                                 |                                                                              |
| ------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| ![[Haekios - thin.png\|50]]![[Taxi-thin.png\|50]] | ![[Kaxi.png\|50]]![[Taega.png\|50]]<br>![[Klari_Square.png\|50]]![[pfr_2.png\|50]] | ![[c-63-k.png\|25]]![[v-160-i.png\|50]]![[v-660-ae.png\|50]]![[c-21-f.png\|25]] | ![[AstralicaSlots_Number-1.png\|50]]<br>![[AstralicaSlots_Number-2.png\|50]] |


/Hæta-Kakla-Tænæ-kiæf-(slot:NoteIndex)-ru-(slot:OctaveDivision)/
where
Slot 1 : Note Index
Slot 2 : Octave Division
but if this is too long to say we can crop it into
/Hækiæf - (slot:NoteIndex) Ru (slot:OctaveDIvision)/

in normal Music Theory, Octave division is 12
in Astralica, Octave division is 16


---

## Astralica Traditional Scale

by borrowing the 12 EDO Major scale from Humans
Astralica also has 2 sets of 7 notes (plus 1 more root note, an octave higher)

Astralica - 16TET Major Alpha Scale
```
0---1---2---3---4---5---6---7---8---9---A---B---C---D---E---F---X
^           ^       ^       ^       ^           ^           ^   ^
```

Astralica - 16TET Major Beta Scale
```
0---1---2---3---4---5---6---7---8---9---A---B---C---D---E---F---X
^           ^       ^   ^           ^           ^       ^       ^
```

---

## Astralica Equal Chunk Scale

here the pitches 0,3,5,9,C,X can stay the same, since both Alpha and Beta share these pitches.
to make grid layouts easier, we will choose pitch 7 and E so that we can minimize the numbers of weird jumps.

Astralica - 16TET Major Standard Scale
```
0---1---2---3---4---5---6---7---8---9---A---B---C---D---E---F---X
^           ^       ^       ^       ^           ^       ^       ^
Do          Re      Mi      Fa      So          La      Ti      Do
```

by using : https://memo2007ultra.wixsite.com/m27u-m2016/keybowoard-2d
we can set the EDO to 16
and by using edoX = 2 and edoY = 1
we can have the following grid

|         |       |       |       |       |       |       |         |       |       |
| ------- | ----- | ----- | ----- | ----- | ----- | ----- | ------- | ----- | ----- |
| 3       | 5     | 7     | 9     | B     | D     | F     | 1       | ==3== | ==5== |
| 2       | 4     | 6     | 8     | A     | ==C== | ==E== | ==0/X== | 2     | 4     |
| 1       | ==3== | ==5== | ==7== | ==9== | B     | D     | F       | 1     | 3     |
| ==0/X== | 2     | 4     | 6     | 8     | A     | C     | E       | 0     | 2     |
making a bit compacted we can have
edoX = 2 and edoY = 3
with lower octave in yellow and higher in red

|         |       |       |       |       |           |         |         |         |     |
| ------- | ----- | ----- | ----- | ----- | --------- | ------- | ------- | ------- | --- |
| 9       | B     | D     | F     | 1     | ==🔴3==   | ==🔴5== | ==🔴7== | ==🔴9== | B   |
| 6       | 8     | A     | ==C== | ==E== | ==🔴0/X== | 2       | 4       | 6       | 8   |
| ==3==   | ==5== | ==7== | ==9== | B     | D         | F       | 1       | 3       | 5   |
| ==0/X== | 2     | 4     | 6     | 8     | A         | C       | E       | 0       | 2   |

and just like in normal 12TET music, to turn a Major scale into a Minor scale, we will flat the 3, 6, 7 pitches, here we will move the 3,6,7 down one 16TET tone. :

```
0---1---2---3---4---5---6---7---8---9---A---B---C---D---E---F---X
^           ^   ^           ^       ^       ^       ^           ^
Do          Re  Mi          Fa      So      La      Ti          Do
```

but here we can see 0,3,4 are some how quite unequal.
in this case, let's move 3 to 2

Astralica - 16TET Minor Standard Scale
```
0---1---2---3---4---5---6---7---8---9---A---B---C---D---E---F---X
^       ^       ^           ^       ^       ^       ^           ^
Do      Re      Mi          Fa      So      La      Ti          Do
```

this is how it looks like on the grid with
by using edoX = 2 and edoY = 1
and green is Major and Red is Minor and Yellow is both

|         |         |         |       |       |         |         |         |       |         |
| ------- | ------- | ------- | ----- | ----- | ------- | ------- | ------- | ----- | ------- |
| 3       | 5       | 7       | 9     | B     | D       | F       | 1       | ==3== | ==🟢5== |
| 2       | 4       | 6       | 8     | A     | ==🟢C== | ==🟢E== | ==0/X== | 2     | ==🔴4== |
| 1       | ==🟢3== | ==🟢5== | ==7== | ==9== | ==🔴B== | ==🔴D== | F       | 1     | 3       |
| ==0/X== | ==🔴2== | ==🔴4== | 6     | 8     | A       | C       | E       | 0     | 2       |


---


## Putting them on a circle

these are the scales we have so far 
done by using : https://memo2007ultra.wixsite.com/m27u-m2016/keybowoard-2d


|                             |                                                    |
| --------------------------- | -------------------------------------------------- |
| Standard Major              | ![[Astralica_16TET_StandardMajor.png\|400]]        |
| Standard Minor              | ![[Astralica_16TET_StandardMinor.png\|400]]        |
| LampLight L-Shape Major     | ![[Astralica_16TET_LampLightLShapeMajor.png\|400]] |
| 2d3u Minor *(Arabic Minor)* | ![[Astralica_16TET_2d3uMinor.png\|400]]            |






