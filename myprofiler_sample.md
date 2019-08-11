# ベンチマークを実行した時のmyprofilerの見え方のサンプル
- [myprofilerサンプル](#myprofilerサンプル)
- [ベンチマークログ](#ベンチマークログ)

## myprofilerサンプル

以下を実行
`[vagrant@localhost ~]$ myprofiler -host=127.0.0.1 -user=isucon -password=isucon -interval=0.2 -delay=10 -top=30 | cut -b 1-200`

```sql
##  2019-08-11 17:55:15.53 +0000
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
##  2019-08-11 17:55:18.34 +0000
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:55:20.37 +0000
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:55:22.38 +0000
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:55:24.41 +0000
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:55:26.43 +0000
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:55:28.47 +0000
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:55:30.49 +0000
   2 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:55:32.51 +0000
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   2 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
##  2019-08-11 17:55:34.53 +0000
   3 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
##  2019-08-11 17:55:36.55 +0000
   4 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:55:38.57 +0000
   8 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   4 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   4 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   3 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
##  2019-08-11 17:55:40.59 +0000
  14 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   5 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   4 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
##  2019-08-11 17:55:42.63 +0000
  17 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  15 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   4 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
##  2019-08-11 17:55:44.65 +0000
  24 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  18 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
   8 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   6 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:55:46.67 +0000
  25 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  24 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   8 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   6 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 commit
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
##  2019-08-11 17:55:48.68 +0000
  25 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  24 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   8 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   6 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 commit
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:55:50.71 +0000
  25 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  24 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
   8 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   6 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:55:52.73 +0000
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  25 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  10 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 commit
##  2019-08-11 17:55:54.76 +0000
  32 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  29 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  14 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 commit
##  2019-08-11 17:55:56.77 +0000
  34 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  32 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  18 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 commit
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
##  2019-08-11 17:55:58.79 +0000
  34 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  32 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  18 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
##  2019-08-11 17:56:00.81 +0000
  34 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  32 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  18 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 commit
##  2019-08-11 17:56:02.84 +0000
  39 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  34 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  18 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
##  2019-08-11 17:56:04.87 +0000
  42 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  22 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
  17 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 commit
##  2019-08-11 17:56:06.89 +0000
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  24 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
##  2019-08-11 17:56:08.91 +0000
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  37 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  24 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 commit
##  2019-08-11 17:56:10.96 +0000
  47 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  25 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 commit
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
##  2019-08-11 17:56:13.08 +0000
  57 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
  19 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
   9 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:56:15.13 +0000
  67 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  39 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
  23 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
##  2019-08-11 17:56:17.18 +0000
  69 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  43 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 commit
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:56:19.26 +0000
  70 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  43 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 commit
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
##  2019-08-11 17:56:21.35 +0000
  80 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  43 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   2 commit
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:56:23.45 +0000
  90 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  43 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   2 commit
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 DROP DATABASE IF EXISTS torb
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
##  2019-08-11 17:56:26.72 +0000
  95 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  43 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   3 commit
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
##  2019-08-11 17:56:29.09 +0000
  95 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  43 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   3 commit
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 DROP DATABASE IF EXISTS torb
##  2019-08-11 17:56:31.11 +0000
  95 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.id AS event_id, e.price AS event_price FROM reservations
  44 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ event_id FROM reservations WHERE user_id = S GROUP BY event_id ORDER BY MAX(IFNULL(canceled_at, reserved_at)) DESC LIMIT N
  43 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num, s.price AS sheet_price, e.price AS event_price FROM reservations r INNER JOIN shee
  41 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ IFNULL(SUM(e.price + s.price), N) FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id INNER JOIN events e ON e.id = r.ev
  27 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets WHERE id NOT IN (SELECT sheet_id FROM reservations WHERE event_id = S AND canceled_at IS NULL FOR UPDATE) AND `rank
  26 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM reservations WHERE event_id = S AND sheet_id = S AND canceled_at IS NULL GROUP BY event_id, sheet_id HAVING reserved_at =
   7 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ r.*, s.rank AS sheet_rank, s.num AS sheet_num FROM reservations r INNER JOIN sheets s ON s.id = r.sheet_id WHERE r.user_id = S OR
   3 commit
   2 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...NULL),(.
   1 INSERT INTO reservations (id, event_id, sheet_id, user_id, reserved_at, canceled_at) VALUES (...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S),(...S
   1 DROP DATABASE IF EXISTS torb
   1 ALTER TABLE reservations ADD KEY event_id_and_sheet_id_idx (event_id, sheet_id)
   1 SELECT /* /home/isucon/torb/webapp/perl/lib/Torb/Web.pm line N */ * FROM sheets ORDER BY `rank`, num
```

## ベンチマークログ

```log
[isucon@localhost bench]$ bin/bench -remotes=127.0.0.1 -output result.json
[  info ] [isu8q-bench] 2019/08/11 17:55:14.515359 dataset.go:300: datapath ./data                                
[  info ] [isu8q-bench] 2019/08/11 17:55:14.698978 bench.go:590: Remotes [127.0.0.1]                              
[  info ] [isu8q-bench] 2019/08/11 17:55:14.699492 bench.go:437: State.Init()                                     
[  info ] [isu8q-bench] 2019/08/11 17:55:14.750031 bench.go:439: State.Init() Done                                
[  info ] [isu8q-bench] 2019/08/11 17:55:14.750071 bench.go:441: requestInitialize()                              
[  info ] [isu8q-bench] 2019/08/11 17:55:17.257998 bench.go:449: requestInitialize() Done                         
[  info ] [isu8q-bench] 2019/08/11 17:55:17.258147 bench.go:454: preTest()                                        
[  info ] [isu8q-bench] 2019/08/11 17:55:17.267521 bench.go:116: preTest: CheckStaticFiles 9.353309ms
[  info ] [isu8q-bench] 2019/08/11 17:55:17.529659 bench.go:116: preTest: CheckCreateUser 262.121596ms
[  info ] [isu8q-bench] 2019/08/11 17:55:17.817449 bench.go:116: preTest: CheckLogin 287.76007ms                  
[  info ] [isu8q-bench] 2019/08/11 17:55:18.351538 bench.go:116: preTest: CheckTopPage 534.067064ms
[  info ] [isu8q-bench] 2019/08/11 17:55:21.779666 bench.go:116: preTest: CheckAdminTopPage 3.427809973s
[  info ] [isu8q-bench] 2019/08/11 17:55:23.614693 bench.go:116: preTest: CheckReserveSheet 1.835002008s
[  info ] [isu8q-bench] 2019/08/11 17:55:23.652532 bench.go:116: preTest: CheckAdminLogin 37.709607ms
[  info ] [isu8q-bench] 2019/08/11 17:55:25.358080 bench.go:116: preTest: CheckCreateEvent 1.705525008s
[  info ] [isu8q-bench] 2019/08/11 17:55:27.666807 bench.go:116: preTest: CheckMyPage 2.304512291s
[  info ] [isu8q-bench] 2019/08/11 17:55:28.183143 bench.go:116: preTest: CheckCancelReserveSheet 516.31008ms
[  info ] [isu8q-bench] 2019/08/11 17:55:28.200549 bench.go:116: preTest: CheckGetEvent 17.383536ms
[  info ] [isu8q-bench] 2019/08/11 17:55:28.253345 bench.go:116: preTest: CheckSheetReservationEntropy 52.76743ms
[  info ] [isu8q-bench] 2019/08/11 17:55:28.253378 bench.go:462: preTest() Done                                   
[  info ] [isu8q-bench] 2019/08/11 17:55:28.253390 bench.go:472: checkMain()                                      
[  info ] [isu8q-bench] 2019/08/11 17:55:29.367303 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/11/actions/reserve Before 20.432275ms
[  info ] [isu8q-bench] 2019/08/11 17:55:30.367658 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/10 Before 4.768483ms
[  info ] [isu8q-bench] 2019/08/11 17:55:31.369434 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/users/4642 Before 484.839806ms
[  info ] [isu8q-bench] 2019/08/11 17:55:32.368285 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/10 Before 632.987632ms
[  info ] [isu8q-bench] 2019/08/11 17:55:33.367578 bench.go:326: Cannot increase Load Level. Reason: SlowPath /admin/api/reports/events/20/sales Before 356.289875ms
[  info ] [isu8q-bench] 2019/08/11 17:55:34.368190 bench.go:326: Cannot increase Load Level. Reason: SlowPath /admin/api/reports/events/11/sales Before 225.296545ms
[  info ] [isu8q-bench] 2019/08/11 17:55:35.367865 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/10 Before 6.352631ms
[  info ] [isu8q-bench] 2019/08/11 17:55:35.683541 bench.go:213: checkMain: CheckCreateEvent 7.430120593s
[  info ] [isu8q-bench] 2019/08/11 17:55:36.368095 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/11/sheets/C/243/reservation Before 163.945489ms
[  info ] [isu8q-bench] 2019/08/11 17:55:36.793034 bench.go:167: checkMain(checkEventReport): CheckEventReport 1.109475116s
[  info ] [isu8q-bench] 2019/08/11 17:55:37.055441 bench.go:189: checkMain(every): CheckSheetReservationEntropy 262.381839ms
[  info ] [isu8q-bench] 2019/08/11 17:55:37.082026 bench.go:213: checkMain: CheckLogin 26.55024ms
[  info ] [isu8q-bench] 2019/08/11 17:55:37.367679 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/11/actions/reserve Before 88.140422ms
[  info ] [isu8q-bench] 2019/08/11 17:55:38.368207 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/11/sheets/C/391/reservation Before 55.297232ms
[  info ] [isu8q-bench] 2019/08/11 17:55:39.368134 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/10 Before 47.650946ms
[  info ] [isu8q-bench] 2019/08/11 17:55:40.368113 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:39.885635849 +0000 UTC m=+25.374353489 リクエストがタイムアウトしました (GET /api/users/4642 ) Before 482.466741ms
[  info ] [isu8q-bench] 2019/08/11 17:55:41.368090 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:39.885635849 +0000 UTC m=+25.374353489 リクエストがタイムアウトしました (GET /api/users/4642 ) Before 1.482451165s
[  info ] [isu8q-bench] 2019/08/11 17:55:42.295543 bench.go:213: checkMain: CheckReserveSheet 5.213495136s
[  info ] [isu8q-bench] 2019/08/11 17:55:42.412868 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:39.885635849 +0000 UTC m=+25.374353489 リクエストがタイムアウトしました (GET /api/users/4642 ) Before 2.527229139s
[  info ] [isu8q-bench] 2019/08/11 17:55:42.767797 bench.go:189: checkMain(every): CheckSheetReservationEntropy 472.225968ms
[  info ] [isu8q-bench] 2019/08/11 17:55:43.367911 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:42.848918937 +0000 UTC m=+28.337636607 リクエストがタイムアウトしました (GET /api/users/259 ) Before 518.98618ms
[  info ] [isu8q-bench] 2019/08/11 17:55:44.367603 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:42.848918937 +0000 UTC m=+28.337636607 リクエストがタイムアウトしました (GET /api/users/259 ) Before 1.518678658s
[  info ] [isu8q-bench] 2019/08/11 17:55:44.390634 bench.go:167: checkMain(checkEventReport): CheckEventReport 1.622790964s
[  info ] [isu8q-bench] 2019/08/11 17:55:44.541044 bench.go:189: checkMain(every): CheckSheetReservationEntropy 150.38931ms
[  info ] [isu8q-bench] 2019/08/11 17:55:45.368145 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:42.848918937 +0000 UTC m=+28.337636607 リクエストがタイムアウトしました (GET /api/users/259 ) Before 2.519223117s
[  info ] [isu8q-bench] 2019/08/11 17:55:46.085047 bench.go:167: checkMain(checkEventReport): CheckEventReport 1.543969197s
[  info ] [isu8q-bench] 2019/08/11 17:55:46.096639 bench.go:213: checkMain: CheckGetEvent 11.571986ms
[  info ] [isu8q-bench] 2019/08/11 17:55:46.099827 bench.go:213: checkMain: CheckStaticFiles 3.165701ms
[  info ] [isu8q-bench] 2019/08/11 17:55:46.368058 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 ) Before 761.806591ms
[  info ] [isu8q-bench] 2019/08/11 17:55:47.368098 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 ) Before 1.761846692s
[  info ] [isu8q-bench] 2019/08/11 17:55:48.367669 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 ) Before 2.761417382s
[  info ] [isu8q-bench] 2019/08/11 17:55:49.368136 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 ) Before 3.761883996s
[  info ] [isu8q-bench] 2019/08/11 17:55:50.367737 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 ) Before 4.761485305s
[  info ] [isu8q-bench] 2019/08/11 17:55:51.367465 bench.go:326: Cannot increase Load Level. Reason: SlowPath / Before 3.563231297s
[  info ] [isu8q-bench] 2019/08/11 17:55:52.368347 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/10 Before 202.633184ms
[  info ] [isu8q-bench] 2019/08/11 17:55:53.368545 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:53.258349609 +0000 UTC m=+38.747067269 リクエストがタイムアウトしました (GET /api/users/3563 ) Before 110.193092ms
[  info ] [isu8q-bench] 2019/08/11 17:55:54.368552 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:53.258349609 +0000 UTC m=+38.747067269 リクエストがタイムアウトしました (GET /api/users/3563 ) Before 1.110199265s
[  info ] [isu8q-bench] 2019/08/11 17:55:55.368395 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:53.258349609 +0000 UTC m=+38.747067269 リクエストがタイムアウトしました (GET /api/users/3563 ) Before 2.110043024s
[  info ] [isu8q-bench] 2019/08/11 17:55:56.103852 bench.go:213: checkMain: CheckAdminTopPage 10.004005384s
[  info ] [isu8q-bench] 2019/08/11 17:55:56.368070 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ ) Before 264.22574ms
[  info ] [isu8q-bench] 2019/08/11 17:55:57.368407 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ ) Before 1.264556475s
[  info ] [isu8q-bench] 2019/08/11 17:55:58.272658 bench.go:167: checkMain(checkEventReport): CheckEventReport 1.664257723s
[  info ] [isu8q-bench] 2019/08/11 17:55:58.382077 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ ) Before 2.278232379s
[  info ] [isu8q-bench] 2019/08/11 17:55:59.369893 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ ) Before 3.266048765s
[  info ] [isu8q-bench] 2019/08/11 17:55:59.828895 bench.go:167: checkMain(checkEventReport): CheckEventReport 1.55621677s
[  info ] [isu8q-bench] 2019/08/11 17:56:00.450448 bench.go:189: checkMain(every): CheckSheetReservationEntropy 621.5244ms
[  info ] [isu8q-bench] 2019/08/11 17:56:00.450773 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ ) Before 4.346929052s
[  info ] [isu8q-bench] 2019/08/11 17:56:01.468580 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/10 Before 737.303039ms
[  info ] [isu8q-bench] 2019/08/11 17:56:02.368580 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/11/actions/reserve Before 34.529894ms
[  info ] [isu8q-bench] 2019/08/11 17:56:03.371381 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 ) Before 751.718486ms
[  info ] [isu8q-bench] 2019/08/11 17:56:04.369302 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 ) Before 1.749638543s
[  info ] [isu8q-bench] 2019/08/11 17:56:05.367788 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 ) Before 2.74812608s
[  info ] [isu8q-bench] 2019/08/11 17:56:06.368307 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 ) Before 3.748645245s
[  info ] [isu8q-bench] 2019/08/11 17:56:07.368053 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 ) Before 4.748391106s
[  info ] [isu8q-bench] 2019/08/11 17:56:08.367809 bench.go:326: Cannot increase Load Level. Reason: SlowPath /admin/ Before 258.513139ms
[  info ] [isu8q-bench] 2019/08/11 17:56:09.369123 bench.go:326: Cannot increase Load Level. Reason: SlowPath /api/events/10 Before 86.16362ms
[  info ] [isu8q-bench] 2019/08/11 17:56:10.377129 bench.go:326: Cannot increase Load Level. Reason: SlowPath /admin/api/reports/events/20/sales Before 170.547605ms
[  info ] [isu8q-bench] 2019/08/11 17:56:11.381580 bench.go:326: Cannot increase Load Level. Reason: SlowPath /admin/api/reports/events/11/sales Before 298.585008ms
[  info ] [isu8q-bench] 2019/08/11 17:56:12.394532 bench.go:326: Cannot increase Load Level. Reason: SlowPath /admin/api/reports/events/11/sales Before 1.311535542s
[  info ] [isu8q-bench] 2019/08/11 17:56:13.392728 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve ) Before 767.115345ms
[  info ] [isu8q-bench] 2019/08/11 17:56:14.387578 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve ) Before 1.76196545s
[  info ] [isu8q-bench] 2019/08/11 17:56:15.373798 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve ) Before 2.748187672s
[  info ] [isu8q-bench] 2019/08/11 17:56:16.379521 bench.go:323: Cannot increase Load Level. Reason: RecentErr 2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve ) Before 3.753908466s
[  info ] [isu8q-bench] 2019/08/11 17:56:17.269564 bench.go:179: checkMain(checkReport): CheckReport 16.819061154s
[  info ] [isu8q-bench] 2019/08/11 17:56:17.269596 bench.go:480: checkMain() Done                                 
[  info ] [isu8q-bench] 2019/08/11 17:56:18.306431 bench.go:486: postTest()                                       
[  info ] [isu8q-bench] 2019/08/11 17:56:28.621746 bench.go:129: postTest: CheckReport 10.313605959s
[  info ] [isu8q-bench] 2019/08/11 17:56:28.622067 bench.go:494: postTest() Done                                  
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631516 bench.go:378: ----- Request counts -----                       
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631545 bench.go:381: POST|/api/actions/login 78                       
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631557 bench.go:381: GET|/api/events/* 34                             
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631567 bench.go:381: POST|/api/events/*/actions/reserve 28
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631576 bench.go:381: GET|/favicon.ico 25                              
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631584 bench.go:381: GET|/css/layout.css 25                           
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631592 bench.go:381: GET|/js/vue.min.js 25                            
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631602 bench.go:381: GET|/css/admin.css 25                            
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631610 bench.go:381: GET|/js/bootstrap-waitingfor.min.js 25
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631619 bench.go:381: GET|/css/bootstrap.min.css 25                    
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631627 bench.go:381: GET|/js/jquery-3.3.1.slim.min.js 25
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631635 bench.go:381: GET|/js/fetch.min.js 25                          
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631643 bench.go:381: GET|/js/app.js 25                                
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631651 bench.go:381: GET|/js/admin.js 25                              
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631662 bench.go:381: GET|/js/bootstrap.bundle.min.js 25
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631674 bench.go:381: POST|/admin/api/actions/login 20
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631682 bench.go:381: DELETE|/api/events/*/sheets/*/*/reservation 20
[  info ] [isu8q-bench] 2019/08/11 17:56:28.631693 bench.go:381: GET|/ 15                                         
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634368 bench.go:381: POST|/api/users 13                               
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634526 bench.go:381: GET|/admin/api/reports/events/*/sales 11
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634537 bench.go:381: GET|/admin/api/events/* 8                        
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634546 bench.go:381: GET|/admin/ 7                                    
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634684 bench.go:381: POST|/admin/api/events/*/actions/edit 6
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634695 bench.go:381: POST|/api/actions/logout 4                       
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634704 bench.go:381: POST|/admin/api/events 4                         
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634712 bench.go:381: POST|/admin/api/actions/logout 2
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634720 bench.go:381: GET|/admin/api/reports/sales 1                   
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634860 bench.go:381: GET|/api/users/* 1                               
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634877 bench.go:384: ----- Other counts ------                        
[  info ] [isu8q-bench] 2019/08/11 17:56:28.634887 bench.go:388: staticfile-200 253                               
[  info ] [isu8q-bench] 2019/08/11 17:56:28.635025 bench.go:391: -------------------------                        
[  info ] [isu8q-bench] 2019/08/11 17:56:28.635056 bench.go:510: get 352                                          
[  info ] [isu8q-bench] 2019/08/11 17:56:28.635209 bench.go:511: post 155                                         
[  info ] [isu8q-bench] 2019/08/11 17:56:28.635219 bench.go:512: delete 20                                        
[  info ] [isu8q-bench] 2019/08/11 17:56:28.635232 bench.go:513: static 253                                       
[  info ] [isu8q-bench] 2019/08/11 17:56:28.640315 bench.go:514: top 15                                           
[  info ] [isu8q-bench] 2019/08/11 17:56:28.640341 bench.go:515: reserve 28                                       
[  info ] [isu8q-bench] 2019/08/11 17:56:28.640497 bench.go:516: cancel 20                                        
[  info ] [isu8q-bench] 2019/08/11 17:56:28.640509 bench.go:517: get_event 34                                     
[  info ] [isu8q-bench] 2019/08/11 17:56:28.640518 bench.go:518: score 904                                        
[  info ] [isu8q-bench] 2019/08/11 17:56:28.662045 bench.go:604: {"job_id":"","ip_addrs":"127.0.0.1","pass":true,"score":904,"message":"ok","error":["2019-08-11 17:55:39.885635849 +0000 UTC m=+25.374353489 リクエストがタイムアウトしました (GET /api/users/4642 )","2019-08-11 17:55:42.848918937 +0000 UTC m=+28.337636607 リクエストがタイムアウトしました (GET /api/users/259 )","2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 )","2019-08-11 17:55:53.258349609 +0000 UTC m=+38.747067269 リクエストがタイムアウトしました (GET /api/users/3563 )","2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ )","2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 )","2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve )","2019-08-11 17:56:17.113228701 +0000 UTC m=+62.601946347 リクエストがタイムアウトしました (GET /admin/ )","2019-08-11 17:56:17.259747269 +0000 UTC m=+62.748464922 リクエストがタイムアウトしました (DELETE /api/events/11/sheets/C/86/reservation )"],"log":["08/11 17:55:29 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/11/actions/reserve","08/11 17:55:30 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/10","08/11 17:55:31 レスポンスが遅いため負荷レベルを上げられませんでした。/api/users/4642","08/11 17:55:32 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/10","08/11 17:55:33 レスポンスが遅いため負荷レベルを上げられませんでした。/admin/api/reports/events/20/sales","08/11 17:55:34 レスポンスが遅いため負荷レベルを上げられませんでした。/admin/api/reports/events/11/sales","08/11 17:55:35 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/10","08/11 17:55:36 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/11/sheets/C/243/reservation","08/11 17:55:37 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/11/actions/reserve","08/11 17:55:38 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/11/sheets/C/391/reservation","08/11 17:55:39 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/10","08/11 17:55:40 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:39.885635849 +0000 UTC m=+25.374353489 リクエストがタイムアウトしました (GET /api/users/4642 )","08/11 17:55:41 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:39.885635849 +0000 UTC m=+25.374353489 リクエストがタイムアウトしました (GET /api/users/4642 )","08/11 17:55:42 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:39.885635849 +0000 UTC m=+25.374353489 リクエストがタイムアウトしました (GET /api/users/4642 )","08/11 17:55:43 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:42.848918937 +0000 UTC m=+28.337636607 リクエストがタイムアウトしました (GET /api/users/259 )","08/11 17:55:44 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:42.848918937 +0000 UTC m=+28.337636607 リクエストがタイムアウトしました (GET /api/users/259 )","08/11 17:55:45 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:42.848918937 +0000 UTC m=+28.337636607 リクエストがタイムアウトしました (GET /api/users/259 )","08/11 17:55:46 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 )","08/11 17:55:47 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 )","08/11 17:55:48 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 )","08/11 17:55:49 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 )","08/11 17:55:50 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:45.606248949 +0000 UTC m=+31.094966598 リクエストがタイムアウトしました (GET /api/users/4554 )","08/11 17:55:51 レスポンスが遅いため負荷レベルを上げられませんでした。/","08/11 17:55:52 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/10","08/11 17:55:53 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:53.258349609 +0000 UTC m=+38.747067269 リクエストがタイムアウトしました (GET /api/users/3563 )","08/11 17:55:54 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:53.258349609 +0000 UTC m=+38.747067269 リクエストがタイムアウトしました (GET /api/users/3563 )","08/11 17:55:55 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:53.258349609 +0000 UTC m=+38.747067269 リクエストがタイムアウトしました (GET /api/users/3563 )","08/11 17:55:56 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ )","08/11 17:55:57 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ )","08/11 17:55:58 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ )","08/11 17:55:59 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ )","08/11 17:56:00 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:55:56.103841529 +0000 UTC m=+41.592559173 リクエストがタイムアウトしました (GET /admin/ )","08/11 17:56:01 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/10","08/11 17:56:02 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/11/actions/reserve","08/11 17:56:03 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 )","08/11 17:56:04 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 )","08/11 17:56:05 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 )","08/11 17:56:06 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 )","08/11 17:56:07 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:02.619659143 +0000 UTC m=+48.108376783 リクエストがタイムアウトしました (GET /api/users/48 )","08/11 17:56:08 レスポンスが遅いため負荷レベルを上げられませんでした。/admin/","08/11 17:56:09 レスポンスが遅いため負荷レベルを上げられませんでした。/api/events/10","08/11 17:56:10 レスポンスが遅いため負荷レベルを上げられませんでした。/admin/api/reports/events/20/sales","08/11 17:56:11 レスポンスが遅いため負荷レベルを上げられませんでした。/admin/api/reports/events/11/sales","08/11 17:56:12 レスポンスが遅いため負荷レベルを上げられませんでした。/admin/api/reports/events/11/sales","08/11 17:56:13 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve )","08/11 17:56:14 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve )","08/11 17:56:15 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve )","08/11 17:56:16 エラーが発生したため負荷レベルを上げられませんでした。2019-08-11 17:56:12.625606072 +0000 UTC m=+58.114323720 リクエストがタイムアウトしました (POST /api/events/11/actions/reserve )"],"load_level":0,"start_time":"2019-08-11T17:55:14.699489971Z","end_time":"2019-08-11T17:56:28.655266233Z"}

```