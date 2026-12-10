# liu_database.md

姓名：刘馨月 | 学号：24001011127 | 大模型：DeepSeek-V4.1-Flash

数据库脚本记录（仅追加，不覆盖）。按执行顺序执行以下 SQL 即可在新机器上重建数据库。

---

## 1. 创建数据库

执行时间：2026-11-30 14:04

```sql
CREATE DATABASE IF NOT EXISTS liu_campus_market
  DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_general_ci;
```

---

## 2. 创建数据表（执行时间：2026-12-03 16:40）

```sql
SET NAMES utf8mb4;

CREATE TABLE IF NOT EXISTS liu_category (
  id INT NOT NULL AUTO_INCREMENT COMMENT '分类主键',
  cat_name VARCHAR(50) NOT NULL COMMENT '分类名称',
  sort INT NOT NULL DEFAULT 0 COMMENT '排序值，越小越靠前',
  PRIMARY KEY (id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='烘焙产品分类表';

CREATE TABLE IF NOT EXISTS liu_product (
  id INT NOT NULL AUTO_INCREMENT COMMENT '产品主键',
  name VARCHAR(100) NOT NULL COMMENT '产品名称',
  cover_img VARCHAR(255) DEFAULT NULL COMMENT '封面图相对路径',
  price DECIMAL(10,2) NOT NULL DEFAULT 0.00 COMMENT '价格（元）',
  category_id INT DEFAULT NULL COMMENT '所属分类 id',
  material VARCHAR(255) DEFAULT NULL COMMENT '主要原料',
  bake_temp VARCHAR(50) DEFAULT NULL COMMENT '烘烤参数',
  description TEXT COMMENT '产品描述',
  is_new TINYINT(1) NOT NULL DEFAULT 0 COMMENT '是否新品：1 是 0 否',
  create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (id),
  KEY idx_category_id (category_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='烘焙产品表';

CREATE TABLE IF NOT EXISTS liu_user (
  id INT NOT NULL AUTO_INCREMENT COMMENT '用户主键',
  username VARCHAR(50) NOT NULL COMMENT '用户名',
  password VARCHAR(100) NOT NULL COMMENT 'bcrypt 密码哈希',
  email VARCHAR(100) DEFAULT NULL COMMENT '邮箱',
  role VARCHAR(20) NOT NULL DEFAULT 'user' COMMENT '角色：admin/user',
  create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '注册时间',
  PRIMARY KEY (id),
  UNIQUE KEY uk_username (username)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

---

## 3. 插入分类测试数据（执行时间：2026-12-03 16:40）

```sql
INSERT INTO liu_category (id, cat_name, sort) VALUES
(1, '法式可颂', 1),
(2, '欧式硬欧', 2),
(3, '日式吐司', 3),
(4, '贝果', 4),
(5, '软欧包', 5),
(6, '碱水面包', 6),
(7, '甜面包', 7),
(8, '披萨', 8);
```

---

## 4. 插入产品测试数据（执行时间：2026-12-03 16:40）

```sql
INSERT INTO liu_product (id, name, cover_img, price, category_id, material, bake_temp, description, is_new, create_time) VALUES
(1, '牛角可颂', 'images/product-1.jpg', 18.00, 1, '高筋面粉、片状黄油、酵母、牛奶', '上下火200℃，18分钟', '层层酥脆的法式经典可颂，采用 27 层折叠工艺，黄油香气浓郁，出炉后表皮金黄。', 1, '2026-11-25 09:10:00'),
(2, '原味贝果', 'images/product-2.jpg', 12.00, 4, '高筋面粉、水、酵母、麦芽糖', '上火220℃/下火200℃，16分钟', '先煮后烤的纽约式贝果，外皮有嚼劲、内里柔软，适合夹入奶油奶酪。', 0, '2026-11-25 09:20:00'),
(3, '全麦欧包', 'images/product-3.jpg', 26.00, 2, '全麦粉、高筋面粉、天然酵种、海盐', '250℃，蒸汽烘烤25分钟', '天然酵种低温发酵 18 小时，麦香醇厚、外壳硬脆，低糖低油的健康之选。', 0, '2026-11-26 10:05:00'),
(4, '生吐司', 'images/product-4.jpg', 22.00, 3, '北海道高筋粉、淡奶油、蜂蜜、黄油', '上下火180℃，35分钟', '日式生吐司，添加淡奶油与蜂蜜，组织细腻拉丝，直接撕着吃也很柔软。', 1, '2026-11-27 08:40:00'),
(5, '碱水结', 'images/product-5.jpg', 15.00, 6, '高筋面粉、碱水、黄油、海盐', '上下火200℃，15分钟', '德式碱水面包，表皮深棕发亮、带独特碱香，粗盐粒提升风味层次。', 0, '2026-11-28 11:15:00'),
(6, '红豆软欧', 'images/product-6.jpg', 20.00, 5, '高筋面粉、红豆馅、淡奶油、酵母', '上下火180℃，20分钟', '柔软软欧包裹自煮蜜红豆，甜度适中，是下午茶的人气单品。', 0, '2026-11-28 16:30:00'),
(7, '经典法棍', 'images/product-7.jpg', 16.00, 2, '法国T65面粉、水、酵母、盐', '230℃，25分钟', '仅用面粉、水、盐和酵母，长时间发酵形成不规则气孔，外脆内韧。', 0, '2026-11-30 09:00:00'),
(8, '肉桂卷', 'images/product-8.jpg', 14.00, 7, '高筋面粉、肉桂粉、红糖、黄油', '上下火190℃，18分钟', '北欧风味肉桂卷，红糖肉桂馅卷入面团，表面淋上薄薄糖霜。', 1, '2026-12-01 10:20:00'),
(9, '芝士披萨', 'images/product-9.jpg', 32.00, 8, '高筋面粉、马苏里拉芝士、番茄酱、意式香肠', '上下火220℃，12分钟', '手工揉制薄底披萨，铺满马苏里拉芝士与意式香肠，拉丝效果十足。', 0, '2026-12-01 15:45:00'),
(10, '巧克力软欧', 'images/product-10.jpg', 24.00, 5, '高筋面粉、可可粉、巧克力豆、淡奶油', '上下火180℃，22分钟', '可可面团中包裹耐烤巧克力豆，浓郁微苦，回温后口感更佳。', 1, '2026-12-02 09:35:00');
```

---

## 5. 插入用户测试数据（执行时间：2026-12-03 16:40）

说明：password 字段存储 bcryptjs 生成的哈希（盐值 10），不可直接使用明文登录。
测试账号明文密码（仅供验收）：
- `admin` / `admin123`（管理员，role=admin）
- `xiaoming` / `123456`（普通用户，role=user）
- 其余用户 `liuxinyue`、`zhangwei`、`wangfang`、`chenjing`、`sunhao`、`liyang` 明文密码均为 `123456`

```sql
INSERT INTO liu_user (id, username, password, email, role, create_time) VALUES
(1, 'admin', '$2b$10$cBjvxhitschjBOp5LRzW4.m0qgmauyNmR9Kw7u6TWoOG9Rlc8dFfq', 'admin@liubake.com', 'admin', '2026-11-20 09:00:00'),
(2, 'xiaoming', '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS', 'xiaoming@163.com', 'user', '2026-11-27 09:12:00'),
(3, 'liuxinyue', '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS', 'liuxinyue@qq.com', 'user', '2026-11-27 14:26:00'),
(4, 'zhangwei', '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS', 'zhangwei@126.com', 'user', '2026-11-28 10:05:00'),
(5, 'wangfang', '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS', 'wangfang@163.com', 'user', '2026-11-29 16:48:00'),
(6, 'chenjing', '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS', 'chenjing@gmail.com', 'user', '2026-12-01 11:30:00'),
(7, 'sunhao', '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS', 'sunhao@qq.com', 'user', '2026-12-02 14:12:00'),
(8, 'liyang', '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS', 'liyang@126.com', 'user', '2026-12-02 19:55:00');
```

---

## 6. 重建后校验（执行时间：2026-12-03 16:45）

```sql
SELECT COUNT(*) AS category_count FROM liu_category;
SELECT COUNT(*) AS product_count FROM liu_product;
SELECT COUNT(*) AS user_count FROM liu_user;

SELECT c.cat_name, COUNT(p.id) AS product_count
FROM liu_category c
LEFT JOIN liu_product p ON p.category_id = c.id
GROUP BY c.id, c.cat_name, c.sort
ORDER BY c.sort ASC, c.id ASC;
```

预期结果：`category_count=8`、`product_count=10`、`user_count=8`。

---

## 7. 修改普通测试用户登录名（执行时间：2026-12-07 11:05）

说明：将 id=2 的普通用户登录名由 `xiaoming` 改为学号 `24001011127`，密码仍为 `123456`（bcrypt 哈希不变）。

```sql
UPDATE liu_user SET username = '24001011127' WHERE id = 2;
```

---

## 8. 修改管理员账号（执行时间：2026-12-07 11:20）

说明：将 id=1 的管理员用户名改为 `lxy24001011127`，密码改为 `123456`（复用 bcrypt 哈希，role 仍为 admin）。

```sql
UPDATE liu_user
SET username = 'lxy24001011127',
    password = '$2b$10$lR3j1x3dsaUovfH11hymTuliBNwHcmeuYT7ScI5JjJRa5F1oWuTaS'
WHERE id = 1;
```

---

## 9. 扩充分类与产品数据（执行时间：2026-12-10 17:10）

说明：新增「蛋糕系列、零食糕点、联名系列」三个分类（自增 id 依次为 10、11、12），并新增 20 款产品（产品 id 11~30），其中面包类补充杏仁可颂、巧克力可颂、芝麻贝果、红豆吐司、碱水棒、菠萝包、夏威夷披萨、培根蘑菇披萨。执行后共 11 个分类、30 款产品。

```sql
INSERT INTO liu_category (cat_name, sort) VALUES ('蛋糕系列', 9), ('零食糕点', 10), ('联名系列', 11);

INSERT INTO liu_product (name, cover_img, price, category_id, material, bake_temp, description, is_new) VALUES
('草莓奶油蛋糕', 'images/product-11.jpg', 158.00, 9, '低筋面粉、淡奶油、新鲜草莓', '170℃ / 35分钟', '松软戚风胚夹入淡奶油与新鲜草莓，生日与纪念日的经典选择。', 1),
('巧克力慕斯蛋糕', 'images/product-12.jpg', 138.00, 9, '黑巧克力、淡奶油、可可粉', '免烤 / 冷藏4小时', '70% 黑巧克力制作的慕斯，入口即化，苦甜平衡。', 0),
('巴斯克芝士蛋糕', 'images/product-13.jpg', 98.00, 9, '奶油奶酪、淡奶油、鸡蛋', '230℃ / 25分钟', '表面焦香、内里半流心的巴斯克芝士，冷藏后风味更浓。', 1),
('提拉米苏', 'images/product-14.jpg', 42.00, 9, '马斯卡彭、手指饼干、咖啡酒', '免烤 / 冷藏6小时', '咖啡浸润的手指饼干与马斯卡彭奶油层层交叠，撒上可可粉。', 0),
('水果千层蛋糕', 'images/product-15.jpg', 68.00, 9, '低筋面粉、淡奶油、当季水果', '平底锅 / 小火摊皮', '二十层薄饼皮夹入奶油与当季水果，口感轻盈不腻。', 0),
('黄油曲奇', 'images/product-16.jpg', 36.00, 10, '黄油、低筋面粉、糖粉', '170℃ / 18分钟', '高比例黄油曲奇，酥松掉渣，配咖啡或红茶都合适。', 0),
('蔓越莓饼干', 'images/product-17.jpg', 32.00, 10, '黄油、低筋面粉、蔓越莓干', '165℃ / 20分钟', '酸甜蔓越莓与黄油饼干结合，切片烘烤，越嚼越香。', 0),
('葡式蛋挞', 'images/product-18.jpg', 8.00, 10, '起酥皮、蛋黄、淡奶油', '210℃ / 22分钟', '千层酥皮包裹焦糖蛋奶馅，出炉温热食用最佳。', 0),
('奶油泡芙', 'images/product-19.jpg', 12.00, 10, '黄油、鸡蛋、淡奶油', '190℃ / 25分钟', '酥脆泡芙壳现灌香草奶油，一口爆浆。', 0),
('蝴蝶酥', 'images/product-20.jpg', 28.00, 10, '起酥皮、黄油、砂糖', '200℃ / 20分钟', '层层折叠的酥皮烘烤成蝴蝶形状，焦糖香气浓郁。', 0),
('自嘲熊联名礼盒', 'images/product-21.jpg', 128.00, 11, '黄油曲奇、玛德琳、联名包装', '常温礼盒', '自嘲熊联名限定礼盒，含曲奇与玛德琳组合，送礼自留都可爱。', 1),
('Pingu 联名曲奇', 'images/product-22.jpg', 88.00, 11, '黄油、低筋面粉、联名铁盒', '170℃ / 18分钟', 'Pingu 联名铁盒曲奇，蓝色企鹅包装，曲奇吃完盒子还能收藏。', 1),
('杏仁可颂', 'images/product-23.jpg', 22.00, 1, '黄油、杏仁片、低筋面粉', '190℃ / 20分钟', '经典可颂表面刷杏仁奶油并铺满杏仁片，出炉撒糖粉，坚果香浓郁。', 1),
('巧克力可颂', 'images/product-24.jpg', 20.00, 1, '黄油、黑巧克力、可可粉', '190℃ / 20分钟', '内裹黑巧克力条，表面淋巧克力酱并筛可可粉，苦甜不腻。', 0),
('芝麻贝果', 'images/product-25.jpg', 13.00, 4, '高筋面粉、白芝麻、麦芽糖', '200℃ / 18分钟', '面团外裹白芝麻，先煮后烤，外皮微韧、内里扎实有嚼劲。', 0),
('红豆吐司', 'images/product-26.jpg', 24.00, 3, '高筋面粉、红豆馅、淡奶油', '180℃ / 40分钟', '绵软吐司卷入自制蜜红豆，撕开可见颗粒红豆，早餐首选。', 1),
('碱水棒', 'images/product-27.jpg', 10.00, 6, '高筋面粉、碱水、海盐', '230℃ / 16分钟', '细长碱水棒，表皮深棕发亮，撒粗海盐，越嚼越香。', 0),
('菠萝包', 'images/product-28.jpg', 12.00, 7, '高筋面粉、黄油、糖酥皮', '180℃ / 20分钟', '港式菠萝包，顶部酥皮裂纹分明，热食外酥内软。', 1),
('夏威夷披萨', 'images/product-29.jpg', 36.00, 8, '高筋面粉、火腿、菠萝、马苏里拉', '250℃ / 12分钟', '火腿与菠萝的经典组合，酸甜咸香，芝士拉丝十足。', 1),
('培根蘑菇披萨', 'images/product-30.jpg', 38.00, 8, '高筋面粉、培根、口蘑、马苏里拉', '250℃ / 12分钟', '烟熏培根搭配新鲜口蘑与罗勒，咸香浓郁。', 0);

-- 说明：本次分类自增 id 实际为 10、11、12，因此按实际 id 修正产品关联
UPDATE liu_product SET category_id = 10 WHERE name IN ('草莓奶油蛋糕','巧克力慕斯蛋糕','巴斯克芝士蛋糕','提拉米苏','水果千层蛋糕');
UPDATE liu_product SET category_id = 11 WHERE name IN ('黄油曲奇','蔓越莓饼干','葡式蛋挞','奶油泡芙','蝴蝶酥');
UPDATE liu_product SET category_id = 12 WHERE name IN ('自嘲熊联名礼盒','Pingu 联名曲奇');

-- 校验
SELECT c.cat_name, COUNT(p.id) AS product_count
FROM liu_category c
LEFT JOIN liu_product p ON p.category_id = c.id
GROUP BY c.id, c.cat_name
ORDER BY c.id;
```

---

## 10. 蛋糕系列与零食糕点扩充至各 8 款（执行时间：2026-12-10 18:05）

说明：蛋糕系列补充抹茶红豆蛋糕、蓝莓芝士蛋糕、黑森林蛋糕；零食糕点补充杏仁瓦片、巧克力布朗尼、抹茶曲奇。执行后蛋糕系列 8 款、零食糕点 8 款，全站共 36 款产品。

```sql
INSERT INTO liu_product (name, cover_img, price, category_id, material, bake_temp, description, is_new) VALUES
('抹茶红豆蛋糕', 'images/product-31.jpg', 118.00, 10, '抹茶粉、红豆、淡奶油、低筋面粉', '170℃ / 35分钟', '抹茶戚风夹入蜜红豆与淡奶油，茶香清苦、红豆微甜。', 1),
('蓝莓芝士蛋糕', 'images/product-32.jpg', 108.00, 10, '奶油奶酪、蓝莓、消化饼干', '160℃ / 50分钟', '重芝士底搭配蓝莓果酱与新鲜蓝莓，酸甜浓郁。', 0),
('黑森林蛋糕', 'images/product-33.jpg', 148.00, 10, '可可粉、淡奶油、樱桃、黑巧克力', '175℃ / 35分钟', '巧克力戚风、樱桃酒奶油与巧克力碎，经典德式风味。', 0),
('杏仁瓦片', 'images/product-34.jpg', 26.00, 11, '杏仁片、蛋清、黄油、砂糖', '150℃ / 15分钟', '薄脆杏仁瓦片，边缘焦香，是下午茶的小巧零嘴。', 0),
('巧克力布朗尼', 'images/product-35.jpg', 22.00, 11, '黑巧克力、黄油、核桃、鸡蛋', '180℃ / 25分钟', '浓郁黑巧布朗尼，表面微裂、内里湿润，夹核桃碎。', 1),
('抹茶曲奇', 'images/product-36.jpg', 30.00, 11, '抹茶粉、黄油、低筋面粉', '165℃ / 18分钟', '抹茶粉与黄油打发烘烤，茶香回甘，配牛奶很合适。', 0);

-- 校验
SELECT c.cat_name, COUNT(p.id) AS product_count
FROM liu_category c
LEFT JOIN liu_product p ON p.category_id = c.id
GROUP BY c.id, c.cat_name
ORDER BY c.id;
```


---
