Docker Access and Setup:

1. download all files [HERE](https://deliveringtechnology.atlassian.net/wiki/spaces/DT/pages/3539077/Updated+files) (click on Down All Files)
2. open downloaded .zip file, go into folder, select everything, press extract, click on '...', go to computer->C drive-> docker-image-files, press ok
3. open cmd prompt and do the following:
4. `cd \docker-image-files`
5. `docker-machine start`
6. `docker-machine env > docker-settings.bat`
7. `docker-settings.bat`
8. `load-and-start-mysql.bat` <-- we have completed setting up the mysql container within Docker
9. `docker exec -it mysql-populated bash`
10. now you are in the linux machine that is the container
11. to check and make sure data is visible --> `mysql -u root --password` after it will say enter password --> `ppp`
12. `use db_grad_cs_1917;`
13. `show tables;`
14. if tables show up then sql setup is complete
15. `exit`
16. Now you are back in the windows laptop machine
17. we will now setup the tomcat --> `load-and-start-tomcat.bat`
18. If we go on Chrome now and type in 192.168.99.100:28080 or 192.168.99.100:28081 the tomcat should be running. If it shows up then we have completed the tomcat setup
19. Now lets setup the load balancer. Go back to cmd prompt:
20. `cd \pf`
21. `cd nginx-1.12.1`
22. `start nginx.exe`
23. If we go back on chrome and type in 'localhost' the tomcat should run automatically. We no longer have to put the entire IP address as we had to before. 

