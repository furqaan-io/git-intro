the goal is to create a file and add sensitive information which you cannot share with anyone means the repo you share and collaborate with others will include the file which further includes the sensitive information but wont be accessible and seen by anyone without system or your working directory 

so i firstly created  a file naemly secret_key.txt in which i added my sensitive information like names of persons with their username , passwords and locations , in vs code terminal then i tried to put they secret_key.txt file into git ignore but as you can see in git status the secret_key.txt is still tracked as unstaged in terminal , so the issue here is that i ran echo command in windows powershell , the windows powershell writes the command in utf 16 encoding , which git cannot read properly , so it treated file as 0 insertions and completely ignored the rule , so i changed my terminal from windows powershell to gitbash terminal , as git uses proper utf 8 encoding whihc gitbash provides so i added secret_key.txt in gitignore in gitbash then checked git status which shows the operation was executed successfully , as the secret_key.txt remains untracked also gitignore file is tracked as i have not staged and moved it to local repo so after running git add and commit command in the gitignore file , now you can see working tree is cleand as secret_key.txt is completely ignored by git as added into gitignore , also gitignore is staged and commited to local repo 

![alt text](<Screenshot 2026-12-24 234009.png>) 
![alt text](<Screenshot 2026-12-24 232902.png>) 
![alt text](<Screenshot 2026-12-24 233949.png>) 
![alt text](<Screenshot 2026-12-24 233959.png>)
![alt text](<Screenshot 2026-12-24 234540.png>) 
![alt text](<Screenshot 2026-12-24 234019.png>) 
![alt text](<Screenshot 2026-12-24 234029.png>) 
![alt text](<Screenshot 2026-12-24 234038.png>) 
![alt text](<Screenshot 2026-12-24 234125.png>) 
![alt text](<Screenshot 2026-12-24 234533.png>)