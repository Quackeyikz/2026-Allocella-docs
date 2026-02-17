# Finally, a good reliable Containerized DB!

I have finally made it use variables instead of hardcoding it.
Glad I HAVEN'T pushed it into the repository, lol.

It's now running in infrastructure repo, by executing `docker-compose up -d`
![DB](img/7_DB_In_A_Container.png)

I legit was having some problem in the db access, it was connecting to my existing and actively listening on the previous port. It is now fixed by using a different port.

## Migrations is now done!
![mig](img/7b_Migrations.png)