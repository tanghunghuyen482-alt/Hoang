import asyncio
import random
import sys

class Universe:
    def __init__(self, id):
        self.id = id
        self.entropy = 0
        self.is_alive = True
        self.constants = {
            "gravity": random.uniform(6.6, 9.8),
            "light_speed": random.randint(200000, 300000),
            "life_probability": random.random()
        }

    async def evolve(self):
        while self.is_alive:
            self.entropy += random.random()
            if self.entropy > 100:
                print(f"🌌 Vũ trụ #{self.id} đã đạt mức nhiệt chết. Đang tái cấu trúc...")
                self.is_alive = False
            await asyncio.sleep(0.1)

async def big_bang():
    print("⚡ Đang khởi động Giao thức Khai sinh... 3.. 2.. 1..")
    universe_count = 0
    
    while True:
        universe_count += 1
        new_universe = Universe(universe_count)
        print(f"✨ Một vũ trụ mới vừa ra đời: ID-{new_universe.id} | G={new_universe.constants['gravity']:.2f}")
        
        # Chạy tiến hóa đa vũ trụ song song
        asyncio.create_task(new_universe.evolve())
        
        await asyncio.sleep(0.5)
        if universe_count > 10: # Giới hạn để máy bạn không biến thành hố đen
            print("\n⚠️ CẢNH BÁO: Đa vũ trụ quá tải! Đang đóng cổng không gian...")
            break

if __name__ == "__main__":
    try:
        asyncio.run(big_bang())
    except KeyboardInterrupt:
        print("\n🛑 Bạn đã dừng dòng chảy thời gian.")
        
