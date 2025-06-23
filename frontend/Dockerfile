# ใช้ node.js เวอร์ชั่น lts ที่เป็น alpline (ขนาดเล็ก)
FROM node:lts-alpine

# กำหนด working directory
WORKDIR /app 

# copy packege files
COPY package*.json ./

# ติดตั้ง dependencies
RUN npm install

# copy โค้ดทั้งหมด
COPY . .

# บอกให้ docker รู้ว่า container จะใช้ port 5173
EXPOSE 5173

# คำสั่งทีสำหรับรัน development server ของ vite
CMD ["npm", "run", "dev"]