# หน้ารวมลิงก์

หน้าเดียวรวมทุกโปรเจค พร้อมลิงก์สั้น เช่น `go.amorndev.workers.dev/fish` เป็นไฟล์ static ล้วน อยู่บน Cloudflare Workers

- เพิ่มโปรเจค: เพิ่มหนึ่งบรรทัดใน `public/_redirects` หนึ่ง `<a class="tile">` ใน `public/index.html` และรูปใน `public/img/`
- เปลี่ยนปลายทาง: แก้ที่ `public/_redirects` ที่เดียว
- เปิดในเครื่อง: `npx wrangler dev`
