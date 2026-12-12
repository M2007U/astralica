
|                             |                                                         |                                           |
| --------------------------- | ------------------------------------------------------- | :---------------------------------------: |
| ![[KosraNi - thin.png\|50]] | ![[empty_128.png\|25]]<br>![[zoiga - rotatate.png\|50]] | ![[KaxiTa.png\|25]]<br>![[pfr_1.png\|50]] |

here we can use the [[🟡 01 _ Kikuo - Kio _ Tree]] concept to navigate through the tree to start identifying family members. By default the navigation starting point is the speaker, however it can be provided say "my brother's wife's sister", that can be a starting reference point as well

to navigate through a family tree, multiple "navigation segments" are chained in a line to act as a guide to navigate the path from a starting point to the target. A single "navigation segment" is structured as below

![[Kio_0-Tree.png\|50]]![[AstralicaSlots_Number-1.png\|50]]![[AstralicaSlots_Number-2.png\|50]]![[AstralicaSlots_Number-3.png\|50]]![[AstralicaSlots_Number-4.png\|50]]


---

# Slot 1 : General Direction

navigating through a family tree sometimes gives a hint of direction, like "going up a generation", "going down a generation", etc. Since this segments has something to do with direction, it id obvious that [[🟡 01 _ Kaxi - Ka _ Space]] will get involved.

| navigation            | pronunciation |         written         |
| --------------------- | ------------- | :---------------------: |
| starting from point   | /kio/         | ![[Kio_0-Tree.png\|50]] |
| go to parent          | /ta/          |   ![[KaxiTa.png\|25]]   |
| go to elder sibling   | /ka/          |   ![[KaxiKa.png\|25]]   |
| go to younger sibling | /kæ/          |  ![[KaxiKae.png\|25]]   |
| switch mate           | /ro/          |   ![[KaxiKo.png\|25]]   |
| go to child           | /tæ/          |  ![[KaxiTae.png\|25]]   |

---

# Slot 2 : Distance / Index Specification (depends)

here we are using [[🟡 04 - Prime Factor Script]] to denote a distance or an index


| navigation            | Number Specifies | What the number means                                                | Special Case                                          |
| --------------------- | ---------------- | -------------------------------------------------------------------- | ----------------------------------------------------- |
| go to elder sibling   | Distance         | Number of Elder siblings between startNode and EndNode + 1           | to specify Eldest, use /ma/![[Maji - Mass.png\|25]]   |
| go to younger sibling | Distance         | Number of Younger siblings between startNode and EndNode + 1         | to specify Youngest, use /ma/![[Maji - Mass.png\|25]] |
| go to child           | Index            | the Ordinal Count of a set of children from the same pair of Parents |                                                       |

>[!faq] where did /ma/ came from ?
> refer to [[🟡 01 - Adjectives]]



>[!example]
>assume we have the following tree
>```mermaid
>flowchart TD
>	PF[father] --> PLUS
>	PM[mother] --> PLUS
>	PLUS[+]
>	PLUS --> SE[Sibling E]
>	PLUS --> Se[...]
>	PLUS --> S1[Sibling +3]
>	PLUS --> S2[Sibling +2]
>	PLUS --> S3[Sibling +1]
>	PLUS --> ME[Me]
>	PLUS --> S4[Sibling -1]
>	PLUS --> S5[Sibling -2]
>	PLUS --> S6[Sibling -3]
>	PLUS --> Sy[...]
>	PLUS --> SY[Sibling Y]
>	MT[Mate] --> PLUS2[+]
>	ME --> PLUS2
>	PLUS2 ---> C1[Child 1]
>	PLUS2 ---> C2[Child 2]
>	PLUS2 ---> C3[Child 3]
>	PLUS2 ---> C4[Child 4]
>```
>
>assume the starting point is "Me", then
>"Sibling +1" should be /kaNi/
>"Sibling +2" should be /kaNæ/
>"Sibling +3" should be /kaNa/
>"Sibling E" is the eldest among the siblings, should be /kaMa/
>"Sibling -1/-2/-3/Y" should be /kæNi/, /kæNæ/, /kæNa/, /kæMa/
>"Child 1/2/3/4" should be /tæNi/, /tæNæ/, /tæNa/, /tæLo/


---


# Slot 3 : Biological Gender Specification (depends or optional)

father or mother ? brother or sister ? husband or wife ? son or daughter ? nephew or niece ? cousin ?
sometime we can attach the gender specification part to provide more information.

when written, we can use [[🟡 04 - Prime Factor Script]]
refer to [[🟡 04 - Biological Gender]]

---

# Slot 4 : extra Kikuo indications (Optional)

the original [[🟡 01 _ Kikuo - Kio _ Tree]] mechanism has it's own operators, however, in this case we already mainly use [[🟡 01 _ Kaxi - Ka _ Space]] as the main operator, the Kikuo Operators over here will act as an "adjective"


| written                   | pronunciation             | original meaning | derived meaning   |
| ------------------------- | ------------------------- | ---------------- | ----------------- |
| ![[Kio_4-Branch.png\|50]] | /kæ - **(slot : index)**/ | go to branch     | has offsprings    |
| ![[Kio_3-Leaf.png\|50]]   | /ka - **(slot : index)**/ | leaf node        | has no offsprings |


---


>[!example] mah father side cousin's comin over ~
>the main idea is to have :
>```
>me ---> father ---> elder brother ---> child(3)(male)
>```
>then translated to Astralica is
>" Koixino sæya KoizTaNi-Kio-tato-kaNi-tæNaTo "


