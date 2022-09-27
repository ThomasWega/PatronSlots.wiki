Here, I go through each settings of the config.yml file.  

## **Permissions**
You can set the player and staff permission. If a player has the permission, he is allowed to join the server even if the server is full, thus bypassing the slot limit  

- Player permission is limited by the limit-slots, if turned on (see Limit Slots for more info)
- Staff permission bypasses the limit-slots, meaning it can always join the server. It also doesn't get the join-message. (see Join Message for more info)  

## Limit Slots
You can limit how many slots can be bypassed by normal player.  

- Player with the staff permission ignore such limit
- You can turn it on/off and allow as many bypasses as you wish  

## Kick Message
You can enable the kick message and it will be handled by the plugin, not by your default spigot.yml settings. If the server is full, and the player doesn't have permissions to bypass the slot limit, he will be sent this message.  

- You can turn it on/off
- You can set your own message  

## Join Message
If the player has the bypass permissions and he does successfully bypass the slot limit, you might want to send him a message. You can do it with the join-message. You might want to set a delay to the message. After the player joins, the delay counter will start and after it ends, the message will be sent to the player.  

- You can turn it on/off
- You can set a delay before for the message is sent, after the player joins
- You can set your own join message
***