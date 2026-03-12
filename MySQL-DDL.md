# MySQL DDL

## users
```sql
CREATE TABLE `users` (
  `id`            bigint       NOT NULL AUTO_INCREMENT,
  `email`         varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `password_hash` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `name`          varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `role`          enum('USER','ADMIN') COLLATE utf8mb4_unicode_ci DEFAULT 'USER',
  `created_at`    datetime     DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;
```

## sneakers
```sql
CREATE TABLE `sneakers` (
  `id`         bigint      NOT NULL AUTO_INCREMENT,
  `brand`      varchar(50) COLLATE utf8mb4_unicode_ci NOT NULL,
  `name`       varchar(100) COLLATE utf8mb4_unicode_ci NOT NULL,
  `price`      int         NOT NULL,
  `drop_at`    datetime    NOT NULL,
  `created_at` datetime    DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;
```

## sneaker_sizes
```sql
CREATE TABLE `sneaker_sizes` (
  `id`         bigint   NOT NULL AUTO_INCREMENT,
  `sneaker_id` bigint   NOT NULL,
  `size`       int      NOT NULL,
  `stock`      int      NOT NULL,
  `updated_at` datetime DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `sneaker_id` (`sneaker_id`),
  CONSTRAINT `sneaker_sizes_ibfk_1`
    FOREIGN KEY (`sneaker_id`) REFERENCES `sneakers` (`id`)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;
```

## orders
```sql
CREATE TABLE `orders` (
  `id`            bigint       NOT NULL AUTO_INCREMENT,
  `user_id`       bigint       NOT NULL,
  `sneaker_id`    bigint       NOT NULL,
  `size`          int          NOT NULL,
  `status`        enum('RESERVED','CONFIRMED','CANCELLED')
                  COLLATE utf8mb4_unicode_ci NOT NULL,
  `reserve_token` varchar(255) COLLATE utf8mb4_unicode_ci NOT NULL,
  `created_at`    datetime     DEFAULT CURRENT_TIMESTAMP,
  `updated_at`    datetime     DEFAULT NULL ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `reserve_token` (`reserve_token`),
  UNIQUE KEY `uk_user_product_size` (`user_id`, `sneaker_id`, `size`),
  KEY `sneaker_id` (`sneaker_id`),
  CONSTRAINT `orders_ibfk_1`
    FOREIGN KEY (`user_id`) REFERENCES `users` (`id`),
  CONSTRAINT `orders_ibfk_2`
    FOREIGN KEY (`sneaker_id`) REFERENCES `sneakers` (`id`)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  COLLATE=utf8mb4_unicode_ci;
```