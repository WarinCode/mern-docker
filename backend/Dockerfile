# ใช้ node.js เวอร์ชั่น lts ที่เป็น alpline (ขนาดเล็ก)
FROM node:lts-alpine

# กำหนด working directory ภายใน container
WORKDIR /app 

# copy ไฟล์ packege.json และ package-lock.json
COPY package*.json ./

# ติดตั้ง dependencies
RUN npm install

# copy โค้ดทั้งหมดในโปรเจคเจ้ามาในไป container
COPY . .

# บอกให้ docker รู้ว่า container จะใช้ port 5000
EXPOSE 5000

# คำสั่งที่จะรันเมื่อ container เริ่มทำงาน
CMD ["npm", "run", "dev"]