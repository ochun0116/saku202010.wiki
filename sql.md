```sql
INSERT INTO `shop_product` (`id`,`name`, `price`, `description`,`inactive`,`created_at`,`category_id`,`user_id`) VALUES (1,'スズキ スペーシア',10000,'スペーシアスペーシアスペーシアスペーシアスペーシアスペーシアスペーシアスペーシアスペーシアスペーシアスペーシア',0,'2020-10-25 05:08:28.207335',1,2);
INSERT INTO `shop_product` (`id`,`name`, `price`, `description`,`inactive`,`created_at`,`category_id`,`user_id`) VALUES (2,'ホンダ N-BOX',10001,'ホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOXホンダ N-BOX',0,'2020-10-25 05:08:38.896394',1,2);
INSERT INTO `shop_product` (`id`,`name`, `price`, `description`,`inactive`,`created_at`,`category_id`,`user_id`) VALUES (3,'ムーヴキャンバス',10002,'ダイハツ ムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバスムーヴキャンバス',0,'2020-10-25 05:08:51.028046',1,2);
INSERT INTO `shop_product` (`id`,`name`, `price`, `description`,`inactive`,`created_at`,`category_id`,`user_id`) VALUES (4,'10式戦車',10003,'10式戦車10式戦車10式戦車10式戦車10式戦車10式戦車10式戦車10式戦車10式戦車10式戦車',0,'2020-10-28 14:38:56.227012',2,2);
INSERT INTO `shop_product` (`id`,`name`, `price`, `description`,`inactive`,`created_at`,`category_id`,`user_id`) VALUES (5,'11式戦車',10004,'11式戦車11式戦車11式戦車11式戦車11式戦車11式戦車11式戦車11式戦車11式戦車11式戦車',0,'2020-10-28 14:52:18.824511',2,2);

INSERT INTO `shop_category` (`id`,`name`) VALUES (1,'軽自動車');
INSERT INTO `shop_category` (`id`,`name`) VALUES (2,'戦車');

INSERT INTO `register_user` (`id`,`password`,`last_login`,`is_superuser`,`email`,`first_name`,`last_name`,`is_staff`,`is_active`,`date_joined`) VALUES (1,'pbkdf2_sha256$180000$sxX0UadDWvtS$MDThn88MFHKesndgAbhGwcdBWMNNHWWUOmujSVhmHtw=','2020-10-26 12:54:03.539447',1,'yoshitakaOkada0214@gmail.com','','',1,1,'2020-10-16 12:45:07.770308');
INSERT INTO `register_user` (`id`,`password`,`last_login`,`is_superuser`,`email`,`first_name`,`last_name`,`is_staff`,`is_active`,`date_joined`) VALUES (2,'pbkdf2_sha256$180000$iLnHegNOn0WN$6rvHMduIrB0v5qz57ytT4+tcTRpnzj1/m5ZWBDPWX4s=','2020-10-22 16:06:12.876198',0,'yafuu_duri@yahoo.co.jp','','',0,1,'2020-10-22 11:23:40.867789');
```