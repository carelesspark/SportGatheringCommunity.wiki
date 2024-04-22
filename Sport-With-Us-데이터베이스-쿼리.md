
-- swithus 데이터베이스 구조 

CREATE DATABASE IF NOT EXISTS `swithus` ;
USE `swithus`;

-- 테이블 swithus.announcement 구조 

CREATE TABLE IF NOT EXISTS `announcement` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) DEFAULT NULL,
  `title` varchar(255) DEFAULT NULL,
  `visit_count` int NOT NULL,
  `writer` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=16 DEFAULT CHARSET=utf8mb3;

-- 테이블 데이터 swithus.announcement:~5 rows (대략적) 

INSERT INTO `announcement` (`id`, `mod_date`, `reg_date`, `content`, `title`, `visit_count`, `writer`) VALUES
	(11, '2024-04-09 00:28:12.380979', '2024-02-27 12:35:37.000000', '공지사항', '공지사항', 21, '관리자'),
	(12, '2024-02-29 11:56:20.000000', '2024-02-29 11:56:20.000000', '공지사항', '공지사항', 0, '관리자'),
	(13, '2024-02-29 12:03:01.680301', '2024-02-29 12:03:01.680301', '공지사항1', '공지사항', 0, '관리자'),
	(14, '2024-04-06 16:47:35.731809', '2024-02-29 12:03:13.598383', '공지사항1', '공지사항', 3, '관리자'),
	(15, '2024-04-12 07:59:11.334759', '2024-02-29 17:19:50.447440', '공지사항 1', '공지사항', 9, '관리자');

-- 테이블 swithus.auth_id 구조 

CREATE TABLE IF NOT EXISTS `auth_id` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `userid` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `userpwd` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKmdw4eaqhmrun7h36fppfche64` (`user_id`),
  CONSTRAINT `FKmdw4eaqhmrun7h36fppfche64` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=8 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.auth_id:~3 rows (대략적) 

INSERT INTO `auth_id` (`id`, `mod_date`, `reg_date`, `userid`, `userpwd`, `user_id`) VALUES
	(1, '2024-02-25 16:19:51.000000', '2024-02-25 16:19:52.000000', '1234', '1234', 1),
	(6, '2024-03-05 12:28:15.546833', '2024-03-05 12:28:15.546833', '123', '123', 18),
	(7, '2024-04-09 00:19:33.298966', '2024-04-09 00:19:33.298966', 'kiae1234', '1234', 19);

-- 테이블 swithus.auth_kakao 구조 

CREATE TABLE IF NOT EXISTS `auth_kakao` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `access_token` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKo63gky371joytoumw0jo2o3yp` (`user_id`),
  CONSTRAINT `FKo63gky371joytoumw0jo2o3yp` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.auth_kakao:~0 rows (대략적) 


-- 테이블 swithus.auth_naver 구조 

CREATE TABLE IF NOT EXISTS `auth_naver` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `access_token` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK51haf6eqevse2tvaphgserk6j` (`user_id`),
  CONSTRAINT `FK51haf6eqevse2tvaphgserk6j` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.auth_naver:~0 rows (대략적) 


-- 테이블 swithus.auth_verification 구조 

CREATE TABLE IF NOT EXISTS `auth_verification` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `is_email_verified` bit(1) NOT NULL,
  `verification_code` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UK_l28cb7ypjhiah0sr2pfqb1ebt` (`verification_code`),
  UNIQUE KEY `UK_gvdp380xppbg3ru0iuwj4t2u0` (`user_id`),
  CONSTRAINT `FK3hu73fuoc5x1j9iypmsv9t5h7` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.auth_verification:~4 rows (대략적) 

INSERT INTO `auth_verification` (`id`, `mod_date`, `reg_date`, `is_email_verified`, `verification_code`, `user_id`) VALUES
	(1, '2024-02-27 16:39:22.864035', '2024-02-27 16:39:22.756560', b'1', 'xr2e3e', 1),
	(3, '2024-02-28 17:04:54.226632', '2024-02-28 17:04:54.169493', b'1', '0IHRt9', NULL),
	(5, '2024-03-05 12:28:15.560341', '2024-03-05 12:28:15.560341', b'0', NULL, 18),
	(6, '2024-04-09 00:19:33.309963', '2024-04-09 00:19:33.309963', b'0', NULL, 19);

-- 테이블 swithus.club 구조 

CREATE TABLE IF NOT EXISTS `club` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `headline` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `introduce` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `name` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `point` int NOT NULL,
  `rank` int NOT NULL,
  `leader_id` bigint DEFAULT NULL,
  `region_id` bigint DEFAULT NULL,
  `sports_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKamx0dxm0l2fexpj6enmdclaw7` (`region_id`),
  KEY `FKltxsup63xi7hgspn1b8ql6s48` (`sports_id`),
  KEY `FKi1d4nqn6cchnv1qh3vbtxfpgr` (`leader_id`),
  CONSTRAINT `FKamx0dxm0l2fexpj6enmdclaw7` FOREIGN KEY (`region_id`) REFERENCES `region` (`id`),
  CONSTRAINT `FKi1d4nqn6cchnv1qh3vbtxfpgr` FOREIGN KEY (`leader_id`) REFERENCES `user` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `FKltxsup63xi7hgspn1b8ql6s48` FOREIGN KEY (`sports_id`) REFERENCES `sports` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=10 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club:~6 rows (대략적) 

INSERT INTO `club` (`id`, `mod_date`, `reg_date`, `headline`, `introduce`, `name`, `point`, `rank`, `leader_id`, `region_id`, `sports_id`) VALUES
	(2, '2024-02-27 13:18:31.000000', '2024-02-27 13:18:32.000000', '12345', '12345', 'hello', 0, 0, 1, 1, 1),
	(4, '2024-02-27 13:19:04.000000', '2024-02-27 13:19:05.000000', '123123', '123123', '123123', 0, 0, 1, 1, 1),
	(6, '2024-03-05 12:16:39.026374', '2024-03-05 12:16:39.026374', '같이 축구 할 회원님들 모집합니다.', '<p>같이 축구해요!</p>', '서울FC', 0, 0, 1, 1, 1),
	(7, '2024-04-12 06:12:09.056398', '2024-04-12 06:12:09.056398', '농구를 사랑하는 모임', '<p>같이 재밌게 농구해요!!</p>', '슬램덩크', 0, 0, 18, 1, 2),
	(8, '2024-04-12 06:13:57.064522', '2024-04-12 06:13:57.064522', '서울을 대표하는 A급 배드민턴 선수들', '<p>잘하는 사람부터 초보자까지 환영합니다!</p>', '우린 A급', 0, 0, 18, 1, 4),
	(9, '2024-04-12 06:15:02.877635', '2024-04-12 06:15:02.877635', '언제나 해도 재밌는 탁구!', '<p>어서오세요!!! 탁구 동호회 탁구하자:) 입니다~</p>', '탁구하자:)', 0, 0, 18, 1, 5);

-- 테이블 swithus.club_image 구조 

CREATE TABLE IF NOT EXISTS `club_image` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `path` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `uuid` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `club_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKkwuf6x01tvxnss7etl9is96th` (`club_id`),
  CONSTRAINT `FKkwuf6x01tvxnss7etl9is96th` FOREIGN KEY (`club_id`) REFERENCES `club` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_image:~3 rows (대략적) 

INSERT INTO `club_image` (`id`, `mod_date`, `reg_date`, `name`, `path`, `uuid`, `club_id`) VALUES
	(1, '2024-04-12 06:12:09.066398', '2024-04-12 06:12:09.066398', 'basketball.jpg', 'club/main/2024/04/12', 'addf97ba-668a-45a6-98fe-5b384c069084', 7),
	(2, '2024-04-12 06:13:57.067517', '2024-04-12 06:13:57.067517', 'badminton.jpg', 'club/main/2024/04/12', '35e2a7e6-e5eb-4708-ab92-03977dcff25e', 8),
	(3, '2024-04-12 06:15:02.882611', '2024-04-12 06:15:02.882611', 'tabletennis.jpg', 'club/main/2024/04/12', '83154546-4e2f-4103-b09b-0878251b4746', 9);

-- 테이블 swithus.club_inquiry 구조 

CREATE TABLE IF NOT EXISTS `club_inquiry` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `comment` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `has_read` tinyint NOT NULL,
  `writer` tinyint NOT NULL,
  `header_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK1avkir2ru0rbbym7nxltvq41` (`header_id`),
  CONSTRAINT `FK1avkir2ru0rbbym7nxltvq41` FOREIGN KEY (`header_id`) REFERENCES `club_inquiry_header` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_inquiry:~0 rows (대략적) 


-- 테이블 swithus.club_inquiry_header 구조 

CREATE TABLE IF NOT EXISTS `club_inquiry_header` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `is_active` tinyint NOT NULL,
  `last_send_time` datetime(6) DEFAULT NULL,
  `last_sender` tinyint NOT NULL,
  `club_id` bigint DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK1q8r58ofmyef408wjgtopi94g` (`club_id`),
  KEY `FKerooifae1ffenum11tdf5c9y1` (`user_id`),
  CONSTRAINT `FK1q8r58ofmyef408wjgtopi94g` FOREIGN KEY (`club_id`) REFERENCES `club` (`id`),
  CONSTRAINT `FKerooifae1ffenum11tdf5c9y1` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_inquiry_header:~0 rows (대략적) 


-- 테이블 swithus.club_member 구조 

CREATE TABLE IF NOT EXISTS `club_member` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `is_active` tinyint NOT NULL,
  `nickname` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `rank` int NOT NULL,
  `club_id` bigint DEFAULT NULL,
  `member_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKf6tl19ih8acrmheidn4xos2tx` (`club_id`),
  KEY `FK70va3a6w75rt2hpwp4cmnj5ht` (`member_id`),
  CONSTRAINT `FK70va3a6w75rt2hpwp4cmnj5ht` FOREIGN KEY (`member_id`) REFERENCES `user` (`id`),
  CONSTRAINT `FKf6tl19ih8acrmheidn4xos2tx` FOREIGN KEY (`club_id`) REFERENCES `club` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=11 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_member:~10 rows (대략적) 

INSERT INTO `club_member` (`id`, `mod_date`, `reg_date`, `is_active`, `nickname`, `rank`, `club_id`, `member_id`) VALUES
	(1, '2024-03-05 12:16:39.122658', '2024-03-05 12:16:39.122658', 1, 'sdfasf', 100, 6, 1),
	(2, '2024-03-05 12:16:59.196590', '2024-03-05 12:16:59.196590', 1, 'sdfasf', 0, 4, 1),
	(3, '2024-03-05 12:28:25.095269', '2024-03-05 12:28:25.095269', 1, '123', 0, 4, 18),
	(4, '2024-03-05 12:28:30.845850', '2024-03-05 12:28:30.845850', 1, '123', 1, 6, 18),
	(5, '2024-04-12 06:12:09.074570', '2024-04-12 06:12:09.074570', 1, '123', 100, 7, 18),
	(6, '2024-04-12 06:13:57.071520', '2024-04-12 06:13:57.071520', 1, '123', 100, 8, 18),
	(7, '2024-04-12 06:15:02.888611', '2024-04-12 06:15:02.888611', 1, '123', 100, 9, 18),
	(8, '2024-04-12 06:17:07.609515', '2024-04-12 06:17:07.609515', 1, 'sdfasf', 1, 7, 1),
	(9, '2024-04-12 06:17:13.177908', '2024-04-12 06:17:13.177908', 1, 'sdfasf', 1, 9, 1),
	(10, '2024-04-12 06:17:16.822844', '2024-04-12 06:17:16.822844', 1, 'sdfasf', 1, 8, 1);

-- 테이블 swithus.club_post 구조 

CREATE TABLE IF NOT EXISTS `club_post` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `title` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `visit_count` int NOT NULL,
  `writer_id` bigint DEFAULT NULL,
  `club_id` bigint DEFAULT NULL,
  `ctgr_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK2l7lgjt45tib0eefwvi889q99` (`writer_id`),
  KEY `FKb4yqhmg9trd239sufaqsq8l66` (`club_id`),
  KEY `FKpv5yuhkxc8d5ef0xw6iwt39rw` (`ctgr_id`),
  CONSTRAINT `FK2l7lgjt45tib0eefwvi889q99` FOREIGN KEY (`writer_id`) REFERENCES `club_member` (`id`),
  CONSTRAINT `FKb4yqhmg9trd239sufaqsq8l66` FOREIGN KEY (`club_id`) REFERENCES `club` (`id`),
  CONSTRAINT `FKpv5yuhkxc8d5ef0xw6iwt39rw` FOREIGN KEY (`ctgr_id`) REFERENCES `club_post_ctgr` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_post:~0 rows (대략적) 


-- 테이블 swithus.club_post_ctgr 구조 

CREATE TABLE IF NOT EXISTS `club_post_ctgr` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_post_ctgr:~0 rows (대략적) 


-- 테이블 swithus.club_post_image 구조 

CREATE TABLE IF NOT EXISTS `club_post_image` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `path` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `uuid` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `post_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKl5jbuyv7gx87brj7t57freiv9` (`post_id`),
  CONSTRAINT `FKl5jbuyv7gx87brj7t57freiv9` FOREIGN KEY (`post_id`) REFERENCES `club_post` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_post_image:~0 rows (대략적) 


-- 테이블 swithus.club_post_like 구조 

CREATE TABLE IF NOT EXISTS `club_post_like` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `member_id` bigint DEFAULT NULL,
  `post_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKg1euxb0yk4i6ki55jlktyqi66` (`member_id`),
  KEY `FK26ywm6cauwb8v5bcigiww561k` (`post_id`),
  CONSTRAINT `FK26ywm6cauwb8v5bcigiww561k` FOREIGN KEY (`post_id`) REFERENCES `club_post` (`id`),
  CONSTRAINT `FKg1euxb0yk4i6ki55jlktyqi66` FOREIGN KEY (`member_id`) REFERENCES `club_member` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_post_like:~0 rows (대략적) 


-- 테이블 swithus.club_post_reply 구조 

CREATE TABLE IF NOT EXISTS `club_post_reply` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `comment` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `post_id` bigint DEFAULT NULL,
  `writer_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKanjlq0b6mijdota145qf6yqg4` (`post_id`),
  KEY `FKjds4er5jbep4s8hpcle0wgy4c` (`writer_id`),
  CONSTRAINT `FKanjlq0b6mijdota145qf6yqg4` FOREIGN KEY (`post_id`) REFERENCES `club_post` (`id`),
  CONSTRAINT `FKjds4er5jbep4s8hpcle0wgy4c` FOREIGN KEY (`writer_id`) REFERENCES `club_member` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.club_post_reply:~0 rows (대략적) 


-- 테이블 swithus.email 구조 

CREATE TABLE IF NOT EXISTS `email` (
  `email_id` bigint NOT NULL AUTO_INCREMENT,
  `email` varchar(255) COLLATE armscii8_bin NOT NULL,
  `email_status` bit(1) NOT NULL,
  PRIMARY KEY (`email_id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.email:~0 rows (대략적) 


-- 테이블 swithus.faq 구조 

CREATE TABLE IF NOT EXISTS `faq` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `answer` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `question` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `ctgr_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKo23hl69xoj28163gxipgl6g5c` (`ctgr_id`),
  CONSTRAINT `FKo23hl69xoj28163gxipgl6g5c` FOREIGN KEY (`ctgr_id`) REFERENCES `faq_ctgr` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.faq:~2 rows (대략적) 

INSERT INTO `faq` (`id`, `mod_date`, `reg_date`, `answer`, `question`, `ctgr_id`) VALUES
	(1, '2024-02-27 15:27:29.807660', '2024-02-27 15:27:29.807660', '상단 메뉴바에 보이는 잇템 메뉴로 들어가서\r\n물품을 필요한 사람들에게 나눠보세요!', '물품을 나눔하고 싶다면?', 2),
	(2, '2024-02-29 17:20:32.754124', '2024-02-27 15:28:06.927088', '상단 메뉴바에 있는 대회 메뉴를 들어가서 사람들과 대회를 \r\n진행해보세요!ㅇㅇ', '대회를 진행해보고싶다면?', 3);

-- 테이블 swithus.faq_ctgr 구조 

CREATE TABLE IF NOT EXISTS `faq_ctgr` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `ctgr_type` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.faq_ctgr:~5 rows (대략적) 

INSERT INTO `faq_ctgr` (`id`, `ctgr_type`) VALUES
	(1, '사이트 이용'),
	(2, '물품 나눔'),
	(3, '소모임'),
	(4, '대회'),
	(5, '기타');

-- 테이블 swithus.greetings 구조 

CREATE TABLE IF NOT EXISTS `greetings` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `member_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKghhwv67rtynt5s3qoaaqx0l6r` (`member_id`),
  CONSTRAINT `FKghhwv67rtynt5s3qoaaqx0l6r` FOREIGN KEY (`member_id`) REFERENCES `club_member` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.greetings:~0 rows (대략적) 


-- 테이블 swithus.greetings_image 구조 

CREATE TABLE IF NOT EXISTS `greetings_image` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `path` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `uuid` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `greetings_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK5nagf0l9ts9cvqnadh9s411ml` (`greetings_id`),
  CONSTRAINT `FK5nagf0l9ts9cvqnadh9s411ml` FOREIGN KEY (`greetings_id`) REFERENCES `greetings` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.greetings_image:~0 rows (대략적) 


-- 테이블 swithus.greetings_like 구조 

CREATE TABLE IF NOT EXISTS `greetings_like` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `greetings_id` bigint DEFAULT NULL,
  `member_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK186ivkvx9nklbsbn3qon9ycwa` (`greetings_id`),
  KEY `FKq1bbw7qgcp1iclukmb2gjfkip` (`member_id`),
  CONSTRAINT `FK186ivkvx9nklbsbn3qon9ycwa` FOREIGN KEY (`greetings_id`) REFERENCES `greetings` (`id`),
  CONSTRAINT `FKq1bbw7qgcp1iclukmb2gjfkip` FOREIGN KEY (`member_id`) REFERENCES `club_member` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.greetings_like:~0 rows (대략적) 


-- 테이블 swithus.inquiry 구조 

CREATE TABLE IF NOT EXISTS `inquiry` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `is_answered` bit(1) NOT NULL,
  `title` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `ctgr_id` bigint DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKjcqrwavphpfii1rso6tpc9h25` (`ctgr_id`),
  KEY `FKlbok25cqo2wrpa9o3xolmb977` (`user_id`),
  CONSTRAINT `FKjcqrwavphpfii1rso6tpc9h25` FOREIGN KEY (`ctgr_id`) REFERENCES `inquiry_ctgr` (`id`),
  CONSTRAINT `FKlbok25cqo2wrpa9o3xolmb977` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.inquiry:~2 rows (대략적) 

INSERT INTO `inquiry` (`id`, `mod_date`, `reg_date`, `content`, `is_answered`, `title`, `ctgr_id`, `user_id`) VALUES
	(5, '2024-02-29 17:18:52.557326', '2024-02-29 17:17:01.693940', '1 대 1 문의 사항', b'1', '1 대 1 문의 사항', 2, 1),
	(6, '2024-04-12 07:17:45.812720', '2024-04-12 07:17:45.812720', '홍보게시판을 사용하고 싶습니다!', b'0', '혹시 홍보게시판는 어떻게 이용할 수 있나요?', 1, 18);

-- 테이블 swithus.inquiry_answer 구조 

CREATE TABLE IF NOT EXISTS `inquiry_answer` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `title` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `inquiry_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK3irhermk3cm96u0y7oiv3ya4p` (`inquiry_id`),
  CONSTRAINT `FK3irhermk3cm96u0y7oiv3ya4p` FOREIGN KEY (`inquiry_id`) REFERENCES `inquiry` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.inquiry_answer:~1 rows (대략적) 

INSERT INTO `inquiry_answer` (`id`, `mod_date`, `reg_date`, `content`, `title`, `inquiry_id`) VALUES
	(3, '2024-02-29 17:18:52.530298', '2024-02-29 17:18:52.530298', '1234', '1234', 5);

-- 테이블 swithus.inquiry_ctgr 구조 

CREATE TABLE IF NOT EXISTS `inquiry_ctgr` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `name` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.inquiry_ctgr:~5 rows (대략적) 

INSERT INTO `inquiry_ctgr` (`id`, `name`) VALUES
	(1, '신고'),
	(2, '건의 사항'),
	(3, '잇템 문의'),
	(4, '클럽 문의'),
	(5, '유저 문의');

-- 테이블 swithus.main_image 구조 

CREATE TABLE IF NOT EXISTS `main_image` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `img_name` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `path` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `uuid` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=103 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.main_image:~22 rows (대략적) 

INSERT INTO `main_image` (`id`, `img_name`, `path`, `uuid`) VALUES
	(81, '01.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\01.jpg', '4d3eaeae-df52-4a09-96a6-ad2516bf7f05'),
	(82, 'promotion3.png', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\promotion3.png', 'd586d87d-2f1e-412c-8d6b-ba3077db545f'),
	(83, '163548038701165286.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\163548038701165286.jpg', 'd8b807be-4321-4fc7-891c-98d2ab78545f'),
	(84, '520827.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\520827.jpg', 'f6d6417b-a584-44fd-8b94-66b7bc9fa4ca'),
	(85, '20090506230707228.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\20090506230707228.jpg', '120d3bd3-3425-457f-b5e8-9714a5e0c8e6'),
	(86, '20171204131928588431.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\20171204131928588431.jpg', 'a92dd277-c36f-4f0f-9297-4c832f9e50da'),
	(87, '4b8f9f1f715548b27fb4a141cb83f509.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\4b8f9f1f715548b27fb4a141cb83f509.jpg', '3ac87856-7b27-43d7-8979-c17dbe725eae'),
	(88, 'promotion1.png', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\promotion1.png', '6262aeab-e7df-4f7d-afb4-c691facf6429'),
	(89, 'soccer.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\soccer.jpg', '5cf4b0eb-6085-4a7b-aca7-e6a657f705b8'),
	(90, '의류 쇼핑몰.png', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\의류 쇼핑몰.png', '3e36c132-0260-4730-9cd2-1e486b533642'),
	(91, 'kakao.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\kakao.jpg', '410d38ef-8969-48a1-9fe6-c9ba3072ed27'),
	(92, 'tag.png', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\tag.png', 'd34fa315-3c61-4ac3-8b16-8acc0dca4699'),
	(93, 'promotion2.png', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\promotion2.png', 'e72455b0-4671-4fdf-892e-47db170b5d84'),
	(94, '캡처.JPG', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\캡처.JPG', '5f3a02c5-fa21-4311-afdc-c8b6c3666113'),
	(95, '의류 쇼핑몰 (3).png', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\의류 쇼핑몰 (3).png', 'b1ef0c6b-b725-4adf-a761-7315e7f8244f'),
	(96, 'FRO-025.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\FRO-025.jpg', 'cad2a882-c222-40dd-9e3e-2247d8a0bcae'),
	(97, '163548038701165286.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\163548038701165286.jpg', '5e461df3-3ec0-4cb7-baed-38d3877d708b'),
	(98, '6399_10649.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\6399_10649.jpg', 'df3a1e14-feda-468e-8418-b9ec60b54822'),
	(99, '01.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\01.jpg', '5255b7a8-a735-4ceb-bc91-65f3c552e738'),
	(100, 'FDR-085.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\FDR-085.jpg', '6e64c169-5235-4799-8c78-d0d7bd15303d'),
	(101, 'badminton.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\badminton.jpg', 'eceb2421-c869-488c-8576-3da83ba8613e'),
	(102, 'badminton.jpg', 'C:\\SportGatheringCommunity\\src\\main\\resources\\static\\images\\main\\badminton.jpg', '47be2f1a-0bbf-47f6-a889-198bf5b883dd');

-- 테이블 swithus.meeting 구조 

CREATE TABLE IF NOT EXISTS `meeting` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `m_addr` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `m_personnel` int NOT NULL,
  `m_place` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `m_time` datetime(6) DEFAULT NULL,
  `title` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `club_id` bigint DEFAULT NULL,
  `ctgr_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKmhcs6yw552w0t0toxwant27f8` (`club_id`),
  KEY `FKdxomrb9rew1bsxwrfocjdr7al` (`ctgr_id`),
  CONSTRAINT `FKdxomrb9rew1bsxwrfocjdr7al` FOREIGN KEY (`ctgr_id`) REFERENCES `meeting_ctgr` (`id`),
  CONSTRAINT `FKmhcs6yw552w0t0toxwant27f8` FOREIGN KEY (`club_id`) REFERENCES `club` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.meeting:~5 rows (대략적) 

INSERT INTO `meeting` (`id`, `mod_date`, `reg_date`, `content`, `m_addr`, `m_personnel`, `m_place`, `m_time`, `title`, `club_id`, `ctgr_id`) VALUES
	(1, '2024-03-05 12:31:36.463191', '2024-03-05 12:31:36.463191', '<p>ㅇㅇㅇㅇ</p>', '경기 성남시 분당구 백현동 532', 10, '카카오 판교 아지트', '2024-03-21 13:30:00.000000', '정기모임', 6, 1),
	(2, '2024-04-12 06:06:59.255117', '2024-04-12 06:06:59.255117', '<p>회식합니다!!</p>', '경기 안산시 단원구 예술대학로 171', 10, '서울예술대학교', '2024-04-12 07:05:00.000000', '회식합니당!', 6, 4),
	(3, '2024-04-12 06:15:48.830806', '2024-04-12 06:15:48.830806', '<p>탁구 정기모임입니다~</p>', '서울 중구 동호로 241', 10, '장충체육관', '2024-04-12 07:15:00.000000', '탁구 정기모임', 9, 1),
	(4, '2024-04-12 06:16:24.923184', '2024-04-12 06:16:24.923184', '<p>배드민턴 정기모임</p>', '서울 중구 동호로 241', 20, '장충체육관', '2024-04-12 07:16:00.000000', '배드민턴 정기모임', 8, 1),
	(5, '2024-04-12 06:16:48.503961', '2024-04-12 06:16:48.503961', '<p>정기모임</p>', '서울 중구 동호로 241', 12, '장충체육관', '2024-04-12 07:16:00.000000', '정기모임입니다~', 7, 1);

-- 테이블 swithus.meeting_ctgr 구조 

CREATE TABLE IF NOT EXISTS `meeting_ctgr` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.meeting_ctgr:~4 rows (대략적) 

INSERT INTO `meeting_ctgr` (`id`, `mod_date`, `reg_date`, `name`) VALUES
	(1, '2024-03-05 12:29:35.000000', '2024-03-05 12:29:36.000000', '정기모임'),
	(2, '2024-03-05 12:29:58.000000', '2024-03-05 12:29:58.000000', '송년회'),
	(3, '2024-03-05 12:30:02.000000', '2024-03-05 12:30:04.000000', '번개모임'),
	(4, '2024-03-05 12:30:09.000000', '2024-03-05 12:30:10.000000', '회식');

-- 테이블 swithus.meeting_member 구조 

CREATE TABLE IF NOT EXISTS `meeting_member` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `meeting_id` bigint DEFAULT NULL,
  `member_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK5o8slagsdk5g0ilj43m1fkm0d` (`meeting_id`),
  KEY `FKba99j6sqrfqxujyfxl6n675ge` (`member_id`),
  CONSTRAINT `FK5o8slagsdk5g0ilj43m1fkm0d` FOREIGN KEY (`meeting_id`) REFERENCES `meeting` (`id`),
  CONSTRAINT `FKba99j6sqrfqxujyfxl6n675ge` FOREIGN KEY (`member_id`) REFERENCES `club_member` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.meeting_member:~5 rows (대략적) 

INSERT INTO `meeting_member` (`id`, `mod_date`, `reg_date`, `meeting_id`, `member_id`) VALUES
	(1, '2024-04-12 06:07:14.621354', '2024-04-12 06:07:14.621354', 2, 4),
	(2, '2024-04-12 06:17:53.490982', '2024-04-12 06:17:53.490982', 5, 5),
	(3, '2024-04-12 06:19:17.443123', '2024-04-12 06:19:17.443123', 5, 8),
	(4, '2024-04-12 06:19:22.752758', '2024-04-12 06:19:22.752758', 4, 10),
	(5, '2024-04-12 06:19:27.126755', '2024-04-12 06:19:27.126755', 3, 9);

-- 테이블 swithus.meeting_reply 구조 

CREATE TABLE IF NOT EXISTS `meeting_reply` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `comment` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `meeting_id` bigint DEFAULT NULL,
  `member_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKcx5b5m0sil25ik8ofeqof47r2` (`meeting_id`),
  KEY `FKd468l6ulbqjn5jhvnycvlnrc7` (`member_id`),
  CONSTRAINT `FKcx5b5m0sil25ik8ofeqof47r2` FOREIGN KEY (`meeting_id`) REFERENCES `meeting` (`id`),
  CONSTRAINT `FKd468l6ulbqjn5jhvnycvlnrc7` FOREIGN KEY (`member_id`) REFERENCES `club_member` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.meeting_reply:~0 rows (대략적) 


-- 테이블 swithus.position 구조 

CREATE TABLE IF NOT EXISTS `position` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `region_id` bigint DEFAULT NULL,
  `sports_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK7aghff3am9n8urjhol4eoui1b` (`region_id`),
  KEY `FK9hh5fghkkumsaam0jim78vhic` (`sports_id`),
  CONSTRAINT `FK7aghff3am9n8urjhol4eoui1b` FOREIGN KEY (`region_id`) REFERENCES `region` (`id`),
  CONSTRAINT `FK9hh5fghkkumsaam0jim78vhic` FOREIGN KEY (`sports_id`) REFERENCES `sports` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.position:~0 rows (대략적) 


-- 테이블 swithus.product 구조 

CREATE TABLE IF NOT EXISTS `product` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `content` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `is_done` tinyint NOT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `visit_count` int NOT NULL,
  `ctgr_id` bigint DEFAULT NULL,
  `sports_id` bigint DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKqvnc66eoqx643warunv07sl26` (`ctgr_id`),
  KEY `FKnp9hewh28a5l40sj3gpjdhbwb` (`sports_id`),
  KEY `FK8woy5eabefvh6ytbe94bntat` (`user_id`),
  CONSTRAINT `FK8woy5eabefvh6ytbe94bntat` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`),
  CONSTRAINT `FKnp9hewh28a5l40sj3gpjdhbwb` FOREIGN KEY (`sports_id`) REFERENCES `sports` (`id`),
  CONSTRAINT `FKqvnc66eoqx643warunv07sl26` FOREIGN KEY (`ctgr_id`) REFERENCES `product_ctgr` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.product:~0 rows (대략적) 


-- 테이블 swithus.product_ctgr 구조 

CREATE TABLE IF NOT EXISTS `product_ctgr` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.product_ctgr:~0 rows (대략적) 


-- 테이블 swithus.product_img 구조 

CREATE TABLE IF NOT EXISTS `product_img` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `path` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `uuid` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `product_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKbnvmhern60vx5hlvaa3ba9u8h` (`product_id`),
  CONSTRAINT `FKbnvmhern60vx5hlvaa3ba9u8h` FOREIGN KEY (`product_id`) REFERENCES `product` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.product_img:~0 rows (대략적) 


-- 테이블 swithus.promotion 구조 

CREATE TABLE IF NOT EXISTS `promotion` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `title` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `visit_count` int NOT NULL,
  `club_id` bigint DEFAULT NULL,
  `writer_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK7qmakvcj78htas2bfduf4l2cd` (`writer_id`),
  KEY `FKgakgp9vp4i7meg3f6r7fmwmhl` (`club_id`),
  CONSTRAINT `FK7qmakvcj78htas2bfduf4l2cd` FOREIGN KEY (`writer_id`) REFERENCES `user` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  CONSTRAINT `FKgakgp9vp4i7meg3f6r7fmwmhl` FOREIGN KEY (`club_id`) REFERENCES `club` (`id`) ON DELETE CASCADE ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=14 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.promotion:~3 rows (대략적) 

INSERT INTO `promotion` (`id`, `mod_date`, `reg_date`, `content`, `title`, `visit_count`, `club_id`, `writer_id`) VALUES
	(10, '2024-04-09 00:16:18.978053', '2024-02-29 12:04:13.454655', '1412', '123', 65, 4, 1),
	(12, '2024-04-12 07:45:14.351248', '2024-04-09 00:16:29.599027', '13123', '12323', 8, 4, 1),
	(13, '2024-04-12 07:57:43.084478', '2024-04-12 07:46:40.099216', '모두가 재밌게 활동하는 배드민턴 소모임입니다!\r\n가입하고 같이 운동해요:)', '배드민턴 소모임 홍보합니다!', 4, 8, 18);

-- 테이블 swithus.promotion_reply 구조 

CREATE TABLE IF NOT EXISTS `promotion_reply` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `content` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `promotion_id` bigint DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKa20gt0wwy8s0x4mu6bmkm1clt` (`promotion_id`),
  KEY `FKdjyv92cr52wqa0xw561fj98be` (`user_id`),
  CONSTRAINT `FKa20gt0wwy8s0x4mu6bmkm1clt` FOREIGN KEY (`promotion_id`) REFERENCES `promotion` (`id`),
  CONSTRAINT `FKdjyv92cr52wqa0xw561fj98be` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.promotion_reply:~0 rows (대략적) 


-- 테이블 swithus.promotion_review 구조 

CREATE TABLE IF NOT EXISTS `promotion_review` (
  `reviewnum` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `grade` int NOT NULL,
  `text` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `promotion_id` bigint DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`reviewnum`),
  KEY `FK2dgy1gyfr37c301i6deq3xi6c` (`promotion_id`),
  KEY `FKms52yka48gd1gvlv12e6gfwwl` (`user_id`),
  CONSTRAINT `FK2dgy1gyfr37c301i6deq3xi6c` FOREIGN KEY (`promotion_id`) REFERENCES `promotion` (`id`),
  CONSTRAINT `FKms52yka48gd1gvlv12e6gfwwl` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.promotion_review:~0 rows (대략적) 


-- 테이블 swithus.region 구조 

CREATE TABLE IF NOT EXISTS `region` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.region:~1 rows (대략적) 

INSERT INTO `region` (`id`, `mod_date`, `reg_date`, `name`) VALUES
	(1, '2024-02-26 15:09:30.000000', '2024-02-26 15:09:31.000000', 'seoul');

-- 테이블 swithus.report_comment 구조 

CREATE TABLE IF NOT EXISTS `report_comment` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `reason` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `ctgr_id` bigint DEFAULT NULL,
  `reply_id` bigint DEFAULT NULL,
  `reporter_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKpka08e2v77yenqjg49sn02x6i` (`ctgr_id`),
  KEY `FK7x3vdb1pe2377obm2tp4j6hlc` (`reply_id`),
  KEY `FKsi7fnhvvr7ht4vrx0jm0n2gfj` (`reporter_id`),
  CONSTRAINT `FK7x3vdb1pe2377obm2tp4j6hlc` FOREIGN KEY (`reply_id`) REFERENCES `promotion_reply` (`id`),
  CONSTRAINT `FKpka08e2v77yenqjg49sn02x6i` FOREIGN KEY (`ctgr_id`) REFERENCES `report_comment_ctgr` (`id`),
  CONSTRAINT `FKsi7fnhvvr7ht4vrx0jm0n2gfj` FOREIGN KEY (`reporter_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.report_comment:~0 rows (대략적) 


-- 테이블 swithus.report_comment_check 구조 

CREATE TABLE IF NOT EXISTS `report_comment_check` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `is_solved` tinyint(1) DEFAULT '0',
  `is_suitabled` tinyint(1) DEFAULT '0',
  `comment_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UK_6f2ygy0igrakpxe8j522ydvdl` (`comment_id`),
  CONSTRAINT `FKofixvk8ykivi35ge3uj2ebb9m` FOREIGN KEY (`comment_id`) REFERENCES `report_comment` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.report_comment_check:~0 rows (대략적) 


-- 테이블 swithus.report_comment_ctgr 구조 

CREATE TABLE IF NOT EXISTS `report_comment_ctgr` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `ctgr_type` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.report_comment_ctgr:~0 rows (대략적) 


-- 테이블 swithus.report_post 구조 

CREATE TABLE IF NOT EXISTS `report_post` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `reason` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `nickname` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `is_solved` tinyint(1) DEFAULT '0',
  `is_suitabled` tinyint(1) DEFAULT '0',
  `post_id` bigint DEFAULT NULL,
  `post_content` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `post_writer` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `ctgr_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKhe9gqj4wnct0pnwc5a42o3dsa` (`ctgr_id`),
  CONSTRAINT `FKhe9gqj4wnct0pnwc5a42o3dsa` FOREIGN KEY (`ctgr_id`) REFERENCES `report_post_ctgr` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.report_post:~5 rows (대략적) 

INSERT INTO `report_post` (`id`, `mod_date`, `reg_date`, `reason`, `nickname`, `is_solved`, `is_suitabled`, `post_id`, `post_content`, `post_writer`, `ctgr_id`) VALUES
	(1, '2024-04-08 23:47:33.581746', '2024-04-08 22:30:45.097844', '개인 정보 유출 신고합니다!', '123', 1, 0, 10, '1412', 'sdfasf', 3),
	(2, '2024-04-08 23:49:59.222221', '2024-04-08 22:33:50.543072', '불필요한 홍보 게시글인 것 같습니다.', '123', 1, 1, 8, '1234', 'sdfasf', 5),
	(3, '2024-04-09 00:16:58.457538', '2024-04-09 00:16:44.362398', '축구 소모임이 아닙니다.', '123', 1, 0, 12, '13123', 'sdfasf', 4),
	(4, '2024-04-09 00:20:04.665586', '2024-04-09 00:19:50.651993', '소모임 운영을 안합니다.', 'park', 1, 0, 12, '13123', 'sdfasf', 4),
	(5, '2024-04-12 07:48:09.390629', '2024-04-12 07:48:09.390629', '배드민턴 소모임인데 운동을 안하네요', 'sdfasf', 0, 0, 13, '모두가 재밌게 활동하는 배드민턴 소모임입니다!\r\n가입하고 같이 운동해요:)', '123', 4);

-- 테이블 swithus.report_post_ctgr 구조 

CREATE TABLE IF NOT EXISTS `report_post_ctgr` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `ctgr_type` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.report_post_ctgr:~5 rows (대략적) 

INSERT INTO `report_post_ctgr` (`id`, `ctgr_type`) VALUES
	(1, '비방 게시글'),
	(2, '부적절한 콘텐츠'),
	(3, '개인정보 유출'),
	(4, '허위 정보'),
	(5, '기타');

-- 테이블 swithus.sports 구조 

CREATE TABLE IF NOT EXISTS `sports` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.sports:~5 rows (대략적) 

INSERT INTO `sports` (`id`, `mod_date`, `reg_date`, `name`) VALUES
	(1, '2024-02-26 15:10:01.000000', '2024-02-26 15:10:02.000000', '축구'),
	(2, '2024-02-28 18:33:49.000000', '2024-02-28 18:33:49.000000', '농구'),
	(3, '2024-02-28 18:33:54.000000', '2024-02-28 18:33:55.000000', '야구'),
	(4, '2024-02-28 18:33:59.000000', '2024-02-28 18:33:59.000000', '배드민턴'),
	(5, '2024-02-28 18:34:38.000000', '2024-02-28 18:34:38.000000', '탁구');

-- 테이블 swithus.user 구조 

CREATE TABLE IF NOT EXISTS `user` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `addr` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `addr_detail` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `birth` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `email` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `gender` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `is_leader` tinyint NOT NULL,
  `name` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `nickname` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `post` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `o_auth_provider` tinyint DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=20 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.user:~3 rows (대략적) 

INSERT INTO `user` (`id`, `mod_date`, `reg_date`, `addr`, `addr_detail`, `birth`, `email`, `gender`, `is_leader`, `name`, `nickname`, `post`, `o_auth_provider`) VALUES
	(1, '2024-02-25 16:20:00.000000', '2024-02-25 16:20:01.000000', NULL, NULL, '20010111', 'adsdff@naver.com', 'male', 1, 'sdfsdf', 'sdfasf', NULL, NULL),
	(18, '2024-03-05 12:28:15.461690', '2024-03-05 12:28:15.461690', NULL, NULL, '20000101', '123@naver.com', 'male', 0, '123', '123', NULL, NULL),
	(19, '2024-04-09 00:19:33.287966', '2024-04-09 00:19:33.287966', NULL, NULL, '20010114', 'park@naver.com', 'male', 0, 'park', 'park', NULL, NULL);

-- 테이블 swithus.user_image 구조 

CREATE TABLE IF NOT EXISTS `user_image` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `name` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `path` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `uuid` varchar(255) COLLATE armscii8_bin DEFAULT NULL,
  `user_id` bigint DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UK_kmuuil8sny6o2cxlbjx4sc43g` (`user_id`),
  CONSTRAINT `FK7k17r807cbxf9pjjb8vlyst7p` FOREIGN KEY (`user_id`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.user_image:~0 rows (대략적) 


-- 테이블 swithus.withdrawal_gathering 구조 

CREATE TABLE IF NOT EXISTS `withdrawal_gathering` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `delete_reason` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `leader` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `name` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.withdrawal_gathering:~1 rows (대략적) 

INSERT INTO `withdrawal_gathering` (`id`, `mod_date`, `reg_date`, `delete_reason`, `leader`, `name`) VALUES
	(2, '2024-02-29 17:24:17.861627', '2024-02-29 17:24:17.861627', '신고로 인한 삭제', 'sdfasf', '축구하자!');

-- 테이블 swithus.withdrawal_user 구조 

CREATE TABLE IF NOT EXISTS `withdrawal_user` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `mod_date` datetime(6) DEFAULT NULL,
  `reg_date` datetime(6) DEFAULT NULL,
  `delete_reason` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `email` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `user_id` varchar(255) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=18 DEFAULT CHARSET=armscii8 COLLATE=armscii8_bin;

-- 테이블 데이터 swithus.withdrawal_user:~8 rows (대략적) 

INSERT INTO `withdrawal_user` (`id`, `mod_date`, `reg_date`, `delete_reason`, `email`, `user_id`) VALUES
	(6, '2024-02-28 01:05:36.648069', '2024-02-28 01:05:36.648069', 'ㅇㅇㅇ', 'kiae1234@naver.com', '12'),
	(7, '2024-02-28 01:07:47.154333', '2024-02-28 01:07:47.154333', 'ㄴㅇㄹㄴㅇㄹ', 'kiae1234@naver.com', '12'),
	(10, '2024-02-28 01:24:10.000328', '2024-02-28 01:24:10.000328', '123123', 'kiae1234@naver.com', '12'),
	(12, '2024-02-28 01:31:23.402739', '2024-02-28 01:31:23.402739', '11', '12312313123@naver.com', '11'),
	(13, '2024-02-29 12:29:32.560099', '2024-02-29 12:29:32.560099', '1234', '1234@naver.com', '1'),
	(14, '2024-02-29 12:32:09.216416', '2024-02-29 12:32:09.216416', '1231', '123421232', '1512'),
	(16, '2024-02-29 12:40:45.549502', '2024-02-29 12:40:45.549502', '124124', '123123@naver.com', '1'),
	(17, '2024-02-29 17:21:25.965754', '2024-02-29 17:21:25.965754', '신고로 인한 삭제', 'sdfsdff@naver.com', '12345');

