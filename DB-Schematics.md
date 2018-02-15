N.B. This will *very* soon be merged into [wielebenwir/commons-booking: Wordpress plugin for managing and booking of common goods.](https://github.com/wielebenwir/commons-booking) 



# Database 

![DB Schematuics](img/CB10_DB_Tables.png)


## cb_timeframes`

```mysql
CREATE TABLE `wp_cb_timeframes` (
  `timeframe_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `location_id` int(11) DEFAULT NULL,
  `item_id` int(11) DEFAULT NULL,
  `set_id` int(11) DEFAULT NULL,
  `date_start` date DEFAULT NULL,
  `date_end` date DEFAULT NULL,
  `description` text,
  `owner_id` int(11) DEFAULT NULL,
  PRIMARY KEY (`timeframe_id`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=utf8;
```


## cb_slots_bookings_relation

```mysql
CREATE TABLE `wp_cb_slots_bookings_relation` (
  `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `slot_id` int(11) DEFAULT NULL,
  `booking_id` int(11) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8;
```


## cb_slots

```mysql
CREATE TABLE `wp_cb_slots` (
  `slot_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `slot_set_id` int(11) unsigned NOT NULL,
  `timeframe_id` int(11) unsigned NOT NULL,
  `order` int(11) NOT NULL,
  `date` date NOT NULL,
  `time_start` time NOT NULL,
  `time_end` time NOT NULL,
  `booking_code` text,
  `status` text,
  `description` text NOT NULL,
  PRIMARY KEY (`slot_id`)
) ENGINE=InnoDB AUTO_INCREMENT=31 DEFAULT CHARSET=utf8;
```


## wp_cb_slot_sets

```mysql
CREATE TABLE `wp_cb_slot_sets` (
  `set_id` bigint(11) unsigned NOT NULL AUTO_INCREMENT,
  `set_group_id` int(11) unsigned NOT NULL,
  `order` int(11) NOT NULL,
  `time_start` time NOT NULL,
  `time_end` time NOT NULL,
  `description` text NOT NULL,
  PRIMARY KEY (`set_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```



## cb_bookings

```mysql
CREATE TABLE `wp_cb_bookings` (
  `booking_id` int(11) unsigned NOT NULL AUTO_INCREMENT,
  `slot_id` int(11) DEFAULT NULL,
  `user_id` int(11) DEFAULT NULL,
  `booking_status` text,
  `comment_id` int(11) DEFAULT NULL,
  `booking_time` datetime DEFAULT NULL,
  `booking_meta` longtext,
  PRIMARY KEY (`booking_id`)
) ENGINE=InnoDB AUTO_INCREMENT=23 DEFAULT CHARSET=utf8;
```


