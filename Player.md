Player (Issue #2) – Adrian

Problems I ran into



1. 'Bullet' object has no attribute 'add_internal'
<img width="615" height="258" alt="AttributeError add_internal when Bullet was not a Sprite" src="https://github.com/user-attachments/assets/492dfb3d-38dd-43a6-b9fd-bbe54dfafde8" />

Got AttributeError: 'Bullet' object has no attribute 'add_internal'. A Group can only hold Sprites, and my file wasn't saved, so the old non-Sprite Bullet was used. I had to  saved the file 
