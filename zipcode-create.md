```
CREATE TABLE `zipcode` (
	`post_code`       VARCHAR(5) NULL,       -- 구역번호 
	`sido`            VARCHAR(20) NULL,      -- 시도
	`sido_eng`        VARCHAR(40) NULL,      -- 시도영문
	`sigun`           VARCHAR(20) NULL,      -- 시군구
	`sigun_eng`       VARCHAR(40)  NULL,     -- 시군구영문
	`eup_myoun`       VARCHAR(20) NULL,      -- 읍면
	`eup_myoun_eng`   VARCHAR(40) NULL,      -- 읍면영문
	`doro_code`       VARCHAR(12) NULL,      -- 도로명코드
	`doro_name`       VARCHAR(80) NULL,      -- 도로명
	`doro_eng`        VARCHAR(80) NULL,      -- 도로명영문
	`jiha_yesno`      VARCHAR(1) NULL,       -- 지하여부
	`building_main`   INT NULL,              -- 건물번호본번
	`building_sub`    INT NULL,              -- 건물번호부번
	`building_manage` VARCHAR(25) NULL,      -- 건물관리번호
	`multi_delivery`  VARCHAR(40) NULL,      -- 다량배달처명
	`sigungu_building` VARCHAR(200) NULL,    -- 시군구용건물명
	`law_dong_code`   VARCHAR(10) NULL,      -- 법정동코드
	`law_dong_name`   VARCHAR(20) NULL,      -- 법정동명
	`ri_name`         VARCHAR(20) NULL,      -- 리명
	`work_dong_name`  VARCHAR(40) NULL,      -- 행정동명
	`mountain_yesno`  VARCHAR(1) NULL,       -- 산여부
	`jibeon_main`     INT NULL,              -- 지번본번
	`emd_serial`      VARCHAR(2) NULL,       -- 읍면동일련번호
	`jibeon_sub`      INT NULL,              -- 지번부번
	`old_post_code` VARCHAR(6) NULL,         -- 구 우편번호
	`old_post_serial` VARCHAR(3) NULL        -- 우편번호일련번호
)
COLLATE='utf8_general_ci'
ENGINE=InnoDB ;
```