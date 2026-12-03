Player (Issue #2) – Adrian

### Problems I ran into



## 1. 'Bullet' object has no attribute 'add_internal'
<img width="615" height="258" alt="AttributeError add_internal when Bullet was not a Sprite" src="https://github.com/user-attachments/assets/492dfb3d-38dd-43a6-b9fd-bbe54dfafde8" />

Got AttributeError: 'Bullet' object has no attribute 'add_internal'. A Group can only hold Sprites, and my file wasn't saved, so the old non-Sprite Bullet was used. I had to  saved the file 




## 2. Bullet appeared but did not move

<img width="790" height="620" alt="image" src="https://github.com/user-attachments/assets/87abe614-27a8-4ee2-a1d9-61d16edb2001" />
<img width="318" height="41" alt="image" src="https://github.com/user-attachments/assets/d2828c94-9ae1-4524-9782-b05f44258722" />


This is because in the line of code where it moves the bullet I have put '+-' instead of '+='

To fix it, i updated to code with the correct '+='

What i have learned is that some mistakes dont cause an error so i actually have to test the game in order to see whats wrong 