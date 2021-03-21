# MDM

The Rock Checkin iPad supports configuration via Mobile Device Management systems. This allows you to remotely configure your iPads with the settings they need to perform check-in. Knowing what configuration keys are available is vital so this page includes a list of all these keys and how to use them.

## Configuration Keys

| Key | Value Type | Default | Description |
| --- | --- | --- | --- |
| checkin_address | URL | _None_ | The URL to use to connect to the check-in page, this must be a secure (https) URL. |
| enable_caching | Boolean | True | If enabled, then the application will use local caching of labels. |
| cache_duration | Integer | 1440 | How long in seconds to cache labels if caching is enabled. |
| enable_label_cutting | Boolean | False | If enabled, then the application will control the cutter automatically on the printer. |
| printer_override | Text | _None_ | When a value is provided and the kiosk is configured for client-side printing this will override the value provided by the server. May contain an IP address or host name for IP based printing or the Bluetooth device name for BLE printing. |
| printer_timeout | Integer | 2 | The number of seconds to wait for the printer to respond when printing labels. |
| bluetooth_printing | Boolean | False | If enabled, then the printer name is assumed to be a Bluetooth device name. |
| in_app_settings | Boolean | True | If enabled, the user will be able to press 5 fingers against the display to activate the in-app settings screen. |
| in_app_settings_delay | Integer | 2 | The number of seconds all 5 fingers must be pressed against the display to activate the settings screen. |
| ui_background_color | String | #636363 | The background color used for certain screens, such as the camera screen. |
| ui_foreground_color | String | #ffffff | The foreground color used for certain screens, such as the camera screen. |
| camera_position | String | front | Which camera to use for scanning barcodes, must contain the value _front_ or the value _rear_. |
| camera_exposure | Double | 0.5 | Can be set to a value between _0.0_ and _1.0_ to adjust the exposure of the camera when scanning barcodes. |
