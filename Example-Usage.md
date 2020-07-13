### Welcome to the unifi wiki!

`c = controller.Controller(host="192.168.1.246")`
`c.username = "your_username"`
`c.password = "your_password"`

`print(c.logged_in) #False`

`c.connect()`

`print(c.logged_in) #True`
`clients = c.get_clients()`

`for client in clients:`
  `if "hostname" in client: 
    `print("Hostname: " + client["hostname"])`
  `print("OUI: " + client["oui"])`
  `print("Network: " + client["network"])`



