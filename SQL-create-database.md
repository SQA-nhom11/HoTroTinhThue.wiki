`CREATE SCHEMA `thuethunhapcanhan` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci ;`
`use thuethunhapcanhan;`

`create table MaSoThue (`
	`id varchar(255) primary key,`
    `ho_ten varchar(255) not null,`
    `cccd varchar(12) not null`
`);`

`create table NguoiNopThue (`
	`id int primary key auto_increment,`
    `ma_so_thue varchar(255) not null unique,`
    `mat_khau varchar(255) not null,`
    `ho_ten varchar(255) not null,`
    `cccd varchar(12) not null,`
    `tinh_thanh varchar(255),`
    `quan_huyen varchar(255),`
    `dia_chi varchar(512),`
    `email varchar(255),`
    `sdt varchar(20),`
    `fax varchar(20),`
    `dai_ly_thue tinyint not null,`
    `ten_dai_ly_thue varchar(255),`
    `ma_so_thue_dlt varchar(255),`
    `tinh_thanh_dlt varchar(255),`
    `quan_huyen_dlt varchar(255),`
    `dia_chi_dlt varchar(512),`
    `email_dlt varchar(255),`
    `sdt_dlt varchar(20),`
    `fax_dlt varchar(20),`
    `so_hop_dong varchar(20),`
    `ngay_hop_dong date,`
    `FOREIGN KEY (ma_so_thue) REFERENCES MaSoThue(id) on delete cascade`
`);`

`create table ToKhaiThue (`
	`id int primary key auto_increment,`
    `nguoi_nop_thue int not null,`
    `cu_tru tinyint not null,`
    `da_nop_tien tinyint not null,`
    `ngay_nop date,`
    `chi_tieu_20 bigint default 0,`
    `chi_tieu_21 bigint default 0,`
    `chi_tieu_22 bigint default 0,`
    `chi_tieu_23 bigint default 0,`
    `chi_tieu_24 bigint default 0,`
    `chi_tieu_25 bigint default 0,`
    `chi_tieu_26 bigint default 0,`
    `chi_tieu_27 bigint default 0,`
    `chi_tieu_28 bigint default 0,`
    `chi_tieu_29 bigint default 0,`
    `chi_tieu_30 bigint default 0,`
    `chi_tieu_31 int default 20,`
    `chi_tieu_32 bigint default 0,`
    `FOREIGN KEY (nguoi_nop_thue) REFERENCES NguoiNopThue(id) on delete cascade`
`);`

`create table BangNopThue (`
	`id int primary key auto_increment,`
    `nguoi_nop_thue int not null,`
    `to_khai_thue int not null,`
    `so_tien_nop bigint default 0,`
    `ngay_nop date,`
    `FOREIGN KEY (nguoi_nop_thue) REFERENCES NguoiNopThue(id) on delete cascade`
`);`