 # Information specific to the installation of Jenkins

 Jenkins currently does not do SSL. There is a TODO about this.

 After running the playbook some manual configuration at the Jenkins side is needed.
 Probabbly this could be automated by enabling the Jenkins REST interface, but since that 
 also means a manual action on a vanilla Jenkins system we decided to do it this way.

 ** When setting this up, do not forget to add in Keycloak a user to the "/Jenkins-admin" group
 or you won't be able to login and change settings.**
 