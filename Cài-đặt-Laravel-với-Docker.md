# [Laravel Series][Part 1] Cài đặt Laravel với Docker

![](https://cdn-images-1.medium.com/max/2000/1*d22uLmzoYTq24BW3PfJfyA.png)

**Laravel** là open source PHP framework rất được developer ưa chuộng và sử dụng nhiều nhất trong cộng đồng PHP framework. Các bạn có thể dễ dàng tìm kiếm lý do tại sao như vậy qua các bài viết trên internet như dễ học, nhiều chức năng, khả năng mở rộng cao,... [(example)](https://www.valuecoders.com/blog/technology-and-apps/laravel-best-php-framework-2017/), còn trong series về Laravel lần này, mình muốn chia sẻ với các bạn những kiến thức thực tế hơn mà mình đã gặp phải trong dự án thực tế. Bài viết đầu tiên, là một kinh nghiệm khi mới vào dự án,và mình thấy thực sự rất hữu ích, đó là cách cài đặt Laravel với Docker.


### Why Docker?
![](https://cdn-images-1.medium.com/max/770/1*QUJ3_WuLiQW4TEGna_S2Kg.jpeg)

Có rất nhiều công cụ hỗ trợ các bạn cài đặt môi trường như Homestead, XAMPP, MAMP, Valet,... Nhưng mình đã quyết định dùng Docker vì những lợi ích sau:

 - Tạo ra môi trường nhanh gọn, không phụ thuộc vào những config global trên môi trường local (ngoại trừ bản thân docker)
 - Không cần setup VM hoặc Vargant
 - Không cần install PHP hoặc Composer Globally
 - Nhất quán môi trường giữa các developer, giữa các OS local như Window hay MacOS

### Xách bàn phím lên và thực hành thôi!!!!
#### 1. Chuẩn bị trước: Docker và Laravel source:
 - Download Docker từ https://www.docker.com/products/docker-engine. Sau đó cài application docker.

 - Laravel source: nếu bạn chưa có sẵn project của Laravel thì có thể clone từ github: https://github.com/laravel/laravel/archive/v5.6.12.tar.gz

 - Install dependence: Install tất cả các library sử dụng mà khôgn cần phải cài đặt composer:
 `docker run --rm -v $(pwd):/app composer/composer install`

 - Môi trường mục tiêu mình sẽ cài đặt:
    + Apache2
    + MySQL 5.7
    + PHP 7.2
    + Xdebug 2.6
    + Laravel 5.7

### 2. Tạo docker-compose.yml file:
 (root folder là ở folder chứa source Laravel)
 - `docker-compose.yml` là file config, nơi định nghĩa các service sẽ sử dụng ở docker. 
 - Qua `docker-compose.yml` chúng ta sẽ quy định OS, cùng với những library cơ bản. Docker file dưới đây sau khi chạy, sẽ cài đặt PHP 7.2, Apache, Xdebug, MySQL cùng 1 số libarry khác. Mình sẽ tạo file `Dockerfile` ở folder \docker\web\

```
version: '3'
services:
  php:
    build: ./docker/web
    volumes:
      - ./:/var/www/html:cached
      - ./docker/web/php.ini:/usr/local/etc/php/php.ini
    working_dir: /var/www/html
    ports:
      - "8080:80"
    links:
      - mysql
  mysql:
    image: mysql:5.7.22
    environment:
      - MYSQL_DATABASE: root
      - MYSQL_ROOT_PASSWORD: root
    ports:
      - "23306:3306"

```

  - Ở đây mình tách riêng ra file `dockerfile` để setting một cách chính xác những library mình cần.

```
FROM php:7.2-apache

RUN pecl install xdebug \
    && docker-php-ext-enable xdebug

RUN apt-get update && apt-get install -y --no-install-recommends \
    mysql-client \
  	libjpeg-dev \
  	libpng-dev \
    libmagickwand-dev \
    libmcrypt-dev \
    libcurl4-openssl-dev \
    git \
    zip \
  && docker-php-ext-configure gd --with-png-dir=/usr --with-jpeg-dir=/usr \
  && docker-php-ext-install gd \
  && docker-php-ext-install zip \
  && docker-php-ext-install exif \
  && docker-php-ext-install mbstring \
  && docker-php-ext-install mysqli pdo pdo_mysql \
  && rm -rf /var/lib/apt/lists/*

# Put apache config for Laravel
COPY apache2-laravel.conf /etc/apache2/sites-available/laravel.conf
RUN a2dissite 000-default.conf && a2ensite laravel.conf && a2enmod rewrite

```

  **Chú ý**:
   + `version`: version của docker-compose, ở đây mình chọn là 3, cũng là version mà trên document của docker recommend.
   + `php` và `mysql` là tên service. Mọi người có thể đặt tùy ý, nhưng hãy nhớ để dùng khi run command
   + `image: mysql:5.7.22`: cài đặt mysql version 5.7 từ image có sẵn trong hub, các bạn có thể tham khảo: https://hub.docker.com/_/mysql/
   + `working_dir: /var/www/html`: Thư mục mặc định khi chạy container. Khi truy cập vào shell, sẽ được tự động điều hướng vào folder này.
   + `ports: - "8080:80"`: Map port `8080` của local với port `80` của docker container. Vì vậy khi access web mình sẽ dùng `localhost:8080`. Tương tự như vậy với `ports:- "23306:3306"`, map port `23306` của local với `3306` của docker container.
   + `volumes: - ./:/var/www/html` : Mount folder `./` (source code folder) vào folder `/var/www/html` của docker. Cụ thể hơn: ![image](https://cdn-images-1.medium.com/max/1600/1*YkSyi6BL3TQSqTrX_AZKKg.png)
   + `links: - mysql`: Link đến service khác, có thể access container của service đó (mysql).
   + `FROM php:7.2-apache`: cài đặt php 7.2 và apache từ image có sẵn trong hub, các bạn có thể tham khảo: https://hub.docker.com/_/php/
   + `RUN ...` : sau `RUN` sẽ là những command được chạy ở OS của docker, mục đích chính là cài những thêm những library bổ trợ

 #### 3. Start laravel
  - Run command: `docker-compose build --no-cache` và đợi một chút để docker build nhé.
  - `docker-compose up -d` để start server Laravel. Khi các bạn thêm tham số `-d`, server sẽ chạy ngầm.
  - `cp .env.example .env` để tạo file .env từ file .env.example
  - `docker-compose exec php php artisan key:generate` để generate key

 #### 4. Kiểm tra thành quả
  - Sau khi đã vượt qua tất cả những bước trên, đã đến lúc chúng ta tận hưởng thành quả. 
  - Check DB connection: Các bạn access DB với thông tin như bên dưới. User/Pass như đã define là root/root
![image](https://user-images.githubusercontent.com/40649408/47992201-9f78b280-e12f-11e8-9020-2bb088a17cf7.png)

　→ Connection success là thành công

 - Tiếp theo các bạn truy cập `http://localhost:8080` nhé ^^

![image](https://user-images.githubusercontent.com/40649408/47993785-c2a56100-e133-11e8-8231-17876af862d3.png)

 #### Một số chú ý sau khi cài đặt:

 - Cách chạy artisan command trong docker: 
    - Để có thể chạy các command artisan quen thuộc, ví dụ như migrate chúng ta sẽ **không** dùng `php artisan migrate` như bình thường, mà thay vào đó chúng ta dùng: <br> `docker-compose exec php php artisan migrate` <br> Cụ thể hơn: ![image](https://cdn-images-1.medium.com/max/1600/1*XtLoc1ZwMLm1XRVY1ifQuA.png)

    - Run phpunit test : `docker-compose exec php ./vendor/bin/phpunit`
 - Chạy các câu lệnh đã có sẵn của docker-compose, giúp bạn kiểm tra trạng thái của docker. Một số câu lệnh cơ bản:
    - Run chạy ngầm: `docker-compose up -d`
    - Stop docker: `docker-compose down`
    - Tham khảo thêm tại https://docs.docker.com/compose/reference/