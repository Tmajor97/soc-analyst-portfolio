This folder contains screenshots of my AWS VPC build

![DB Route Table](screenshots/04-db-route-table-isolated.png)


### 4. Route Table Isolation (Zero Trust)
The DB subnet has no path to the internet. Even if the DB is compromised, there is no route for an attacker to exfiltrate data.
![DB Route Table](screenshots/04-db-route-table-isolated.png)

### 5. Database Security Group (Least Privilege)
The DB only accepts traffic on port 3306 from the App subnet.
![DB Security Group](screenshots/05-db-security-group3.png)
