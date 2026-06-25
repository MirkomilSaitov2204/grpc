# syntax=docker/dockerfile:1
FROM php:8.4-cli

# $PHPIZE_DEPS — pecl uchun build vositalari (gcc, make, autoconf...). Busiz
# `pecl install` ishlamaydi. Qolganlari: git/unzip (composer), protoc (kod generatsiya),
# libzip/zlib (zip va grpc uchun).
RUN apt-get update && apt-get install -y --no-install-recommends \
        $PHPIZE_DEPS git unzip libzip-dev zlib1g-dev libsqlite3-dev protobuf-compiler \
    && rm -rf /var/lib/apt/lists/*

# Laravel uchun PHP kengaytmalari
RUN docker-php-ext-install pdo pdo_sqlite zip sockets

# gRPC/Protobuf C-kengaytmalari:
#   protobuf — xabarlarni tez serializatsiya qiladi
#   grpc     — PHP client uchun (order servisi); auth'ga shart emas, lekin bir xil
#              image hamma servisga yarashi uchun shu yerda o'rnatamiz.
# DIQQAT: grpc kompilyatsiyasi bir necha daqiqa davom etadi (faqat birinchi build'da).
RUN pecl install protobuf && pecl install grpc \
    && docker-php-ext-enable protobuf grpc

# Composer (rasmiy image'dan ko'chiramiz)
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# RoadRunner binari (rasmiy image'dan ko'chiramiz)
COPY --from=ghcr.io/roadrunner-server/roadrunner:2025.1 /usr/bin/rr /usr/local/bin/rr

# grpcurl — serverni qo'lda sinash uchun ("gRPC ning curl"i), Docker ichida ishlatamiz
COPY --from=fullstorydev/grpcurl:latest /bin/grpcurl /usr/local/bin/grpcurl

WORKDIR /app
EXPOSE 9001

# Konteyner ishga tushganda gRPC serverni ko'taradi (boshqa buyruqlar uni override qiladi)
CMD ["rr", "serve", "-c", ".rr.yaml"]
