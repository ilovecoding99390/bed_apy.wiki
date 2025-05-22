

# **Bed_APY Python Examples**  

## **Teleporting a Player Randomly**  
```python
import bed_apy  
import asyncio  
import random  

async def main():  
    await bed_apy.connect("127.0.0.1:8080")  
    await bed_apy.listen("PlayerMessage")
    # Generate random teleport destination  
    x, y, z = random.randint(-100, 100), random.randint(50, 100), random.randint(-100, 100)  
    await bed_apy.command(f"tp @p {x} {y} {z}")  

    print(f"Teleported player to {x}, {y}, {z}")  
    await bed_apy.close()  

asyncio.run(main())  
```
---

## **Making the Player Say Hello & Goodbye**  
```python
import bed_apy  
import asyncio  

async def main():  
    await bed_apy.connect("127.0.0.1:8080")  

    await bed_apy.listen("PlayerMessage")  
    await bed_apy.command("me Hello, demons of the void!")  
    await asyncio.sleep(5)  
    await bed_apy.command("me Goodbye, may chaos consume you!")  

    await bed_apy.close()  

asyncio.run(main())  
```
---

## **Make a Player Say Random Things**  
```python
import bed_apy  
import asyncio  
import random  

async def main():  
    await bed_apy.connect("127.0.0.1:8080")  
    await bed_apy.listen("PlayerMessage")
    messages = [
        "I am the ruler of all mobs!",
        "Why is there lava above me?!",
        "Nothing to see here...",
        "Send help, it's raining cows!",
        "Anyone else seeing creepers multiplying?"
    ]  

    await bed_apy.command(f"me {random.choice(messages)}")  
    await bed_apy.close()  

asyncio.run(main())  
```
