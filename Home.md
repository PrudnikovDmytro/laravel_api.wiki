<p>git clone https://github.com/PrudnikovDmytro/laravel_api.git</p>
<p>cd laravel_api</p>
<p>Change root directory to ../laravel_api/public</p>
<p>composer update</p>
<p>cp .env.example .env</p>
<p>php artisan key:generate</p>
<p>Change DB Connection Parameters in .env</p>
<p>php artisan migrate</p>
<p>sudo chgrp -R www-data storage bootstrap/cache</p>
<p>sudo chmod -R ug+rwx storage bootstrap/cache</p>
<br />
<br />
<p>Command you use to set up the cron job to run every 2 days at 23:47.<p>
<p>47 23 */2 * *  php artisan sum</p>


