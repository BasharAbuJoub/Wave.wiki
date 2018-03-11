# Installation
1.	Clone (Or download and extract .zip) the following repository from github using the link below:
https://github.com/beshographix/Wave
2.	Install composer package on the server if not installed.
3.	Run (composer install) from inside the project.
4.	Optional: Run (yarn) 
Note: Yarn package is required.
5.	Run (cp .env.example .env) to create the project config file.
6.	Run (php artisan key:generate) to create encryption key.
7.	Edit the .env file with database information, queue driver & mail driver
And set the link for the website
8.	Run (php artisan migrate)
9.	You should keep a console tab run (php artisan queue:work) which will take care of deleting announcments and sending emails to admins upon announcement creation.
10.	To keep the queue worker running permenantly in the background you should use a process monitor like Supervisor to ensure that the queue worker does not stop running 
For more info : https://laravel.com/docs/5.6/queues#supervisor-configuration


# NOTES
-	A super admin will be created for the first time with the following credentials:
	* Email: admin@admin.com
	* Password: admin
-	To start feeding the database: 
1. Register the users first
2. Add the Halls / Offices devices
3. Then feed the database with schedule data

-	Any Hall/User delete will result in deletion of any associated lectures.
-	Feeding the database with new schedule will result in resetting the lectures table.
-	The instructor may not have an office device.

