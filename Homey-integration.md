## How to install
...


## Supported entities
* light


## Configuration

Configuration in `config.json`:

      {
      "data": {
         "ip": "192.168.0.2"
      },
      "friendly_name": "Homey",
      "id": 1,
      "plugin": "homey",
      "type": "homey"
      }


## Homey App - YIO Remote communication
YIO Remote connects to the Homey app via websockets. The following commands are sent on connection.

When the connection is established, Homey app sends the following JSON data to confirm the connection.
      
      {
      "type": "connected"
      }

Homey app ask the remote to send over the configured entities with the command:

      {
      "type": "command",
      "command": "get_config"
      }

YIO Remote gets the entities from the configuration file and sends over a list of entity ids to the Homey app:

      {
      "type": "command",
      "command": "send_config",
      "data": 
        {
        "entity_id": "livingroom_lamp"
        },
        "entity_id": "kitchen_lamp"
        }
      }

After receiving the entity ids, Homey App sends the current states and properties of the entities:

      {
      "type": "command",
      "command": "send_states",
      "data":
        {
        "entity_id": "livingroom_lamp",
        "state": "on",
        "brightness": 50,
        "friendly_name": "Living room lamp",
        "supported_features": ["BRIGHTNESS", "COLOR", "COLORTEMP"]
        },
        {
        "entity_id": "kitchen_lamp",
        "state": "off",
        "brightness": 0,
        "friendly_name": "Kitchen lamp",
        "supported_features": ["BRIGHTNESS"]
        }
      }

When an event occurs in Homey, the Homey app sends an update to the remote:

      {
      "type": "event",
      "data":
        {
        "entity_id": "livingroom_lamp",
        "state": "off",
        "brightness": 0
        }
      }