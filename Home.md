Welcome to the WISPBill-Web-App wiki!

Install Steps  
1. Clone Repo to a Directory with a Web Server configured for a larvael app  
2. Run composer update  
3. Make a .env file with a 32 Character String for the APP_Key and add DB settings  
4. Run php artisan key:generate  
5. Run php artisan migrate  
6. Go to https://127.0.0.1/ or whatever address the web server is at  
7. Click on Register a new membership if this is a clean install (Empty DB) the account you make will default to admin any accounts made on this page after the first will be locked out pending admin approval  
8. After making an account click on the gears to go to the settings page and modify as needed  
9. Verify this Cron Job runs every minute `php /path/to/artisan schedule:run >> /dev/null 2>&1
`

Dependencies For WISPBill  
* [Nmap](https://nmap.org/)