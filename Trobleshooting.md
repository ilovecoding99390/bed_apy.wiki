# Common Troubleshooting  

## Asynchronous Issues  
- **Remember all functions are asynchronous** → Always use `await` when calling them!  
- **Event loop errors** → If you see `RuntimeError: Event loop is closed`, try using `asyncio.run()` instead of `loop.run_until_complete()`.  

## Running Code Out of Order  
- **Run `bed_apy.connect()` first** → This initializes the connection before calling other functions.  
- **`bed_apy.command()` requires `bed_apy.listen(PlayerMessage)` first** → Ensure the listener is active before sending commands.  

## Connection Issues
- **Make sure you are on the internet**, Yes this needs internet.  
- **Server not responding?** → Check if the Bedrock server is running and accessible.  
- **Firewall blocking connection?** → Ensure the correct ports are open for communication.  

## Dependency Issues  
- **Missing dependencies?** → Run `pip install -r requirements.txt` to ensure all required packages are installed.  
- **Version conflicts?** → Check for incompatible versions using `pip list`.  

## Finally 
-If nothing helps most functions have debug flags 
