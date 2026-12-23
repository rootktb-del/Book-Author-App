
# The biggest Docker problem I faced:

The biggest problem was that whenever I tried running a docker server, the website would give me an error saying that "sessions DB doesn't exist", when the migration for it existed in the same migration that creates the "user" table

So I put it in a seperate file and tried running again while wiping the old database, but it still gave the same problem

I kept looking for solutions and asked AI, and every solutio it gave didn't work

In the end, AI suggested running with persistent data stored locally, and it worked

# The most important Git and GitHub lesson I learned:

I learned that studying something and doing it yourself are different, I understood how Git and Github worked, but when I actually worked with it I realised that there were many small details that you would only know by actually working with Git and Github

For example: making sure the correct files are staged before committing, setting up my Git identity, checking which files should be excluded, verifying that my changes were successfully pushed to GitHub, and many more.

I also learned how to write commits in a proffesional way. Before this, I used to commit with any random letters as a note or without writing any notes.

# Challenges I faced deploying to a VPS and how I overcame them:

While building the docker image I had a problem where the VPS needed node, so I added {FROM node:22 AS frontend} to the Dockerfile, and the image was built.

After everything was done and the project started running, I ran into the same problem as the one in assignement 2, the project couldn't see the "sessions" table, I checked if the table exists using the VPS terminal, and it did exist.

I tried doing the same thing I did on assignement 2 with the persistent data, but it still didn't work, and I couldn't find a solution for it, I'm not sure if the problem is in my laptop or what