# Keypad Gatekeeper

A small ESP32-based access-code prototype. A user enters a code on a 4×4 keypad; the ESP32 sends it to a FastAPI server, which checks the code against a SQLite database. LEDs indicate whether the server accepted or rejected the code.

> **Prototype only:** This project is for learning and experimentation. It is not a complete or production-ready access-control system. The current sketch signals the result with LEDs; it does not operate a lock or other door actuator.

## How it works

1. The FastAPI server creates the SQLite database table if it does not already exist.
2. An access-code record can be added to the server through its API.
3. The ESP32 connects to Wi-Fi and waits for keypad input.
4. Pressing `#` submits the entered characters to the server. Pressing `*` clears the current input.
5. The ESP32 sends an HTTP GET request to the server with the entered code in the URL path.
6. A `200 OK` response turns on the green LED for five seconds. Any other response turns on the yellow LED for five seconds. The red LED is on while idle.

The ESP32 and server must be on the same reachable network, and the server address configured in the sketch must point to the computer running the API.

## Components

### ESP32 firmware

The Arduino sketch in [`ESP32_code/main_sketch/main_sketch.ino`](./ESP32_code/main_sketch/main_sketch.ino):

- Connects to Wi-Fi using settings from `secrets.h`.
- Reads keypad input and submits it when `#` is pressed.
- Sends the submitted value to the server using `HTTPClient`.
- Uses the response status to control the LEDs.
- Prints status and entered input to the serial monitor.

The `Keypad` Arduino library is required. Install it through the Arduino IDE Library Manager, and install the ESP32 board support package if it is not already available.

### FastAPI server

[`main.py`](./main.py) defines the API and database model. It uses FastAPI and SQLModel, with SQLite storing records in `database.db` in the server’s current working directory.

Each access-code record has an owner label and a numeric password. The owner is descriptive; the current firmware checks the password.

### SQLite database

The `AccessCode` table is created automatically when the server starts. Records remain in `database.db` across server restarts. Treat this file as sensitive because it contains access codes.

## Hardware wiring

The pin assignments below are taken from the sketch. Check your particular ESP32 board and components before wiring.

| Component | ESP32 GPIO |
| --- | --- |
| Red LED | 4 |
| Green LED | 16 |
| Yellow LED | 17 |
| Keypad row 1 | 18 |
| Keypad row 2 | 19 |
| Keypad row 3 | 21 |
| Keypad row 4 | 22 |
| Keypad column 1 | 27 |
| Keypad column 2 | 26 |
| Keypad column 3 | 25 |
| Keypad column 4 | 33 |

Use an appropriate current-limiting resistor with each LED. Confirm the keypad row and column wiring against the keypad’s pinout; pin order can vary between models.

## Requirements

- Python 3.13 or newer
- [`uv`](https://docs.astral.sh/uv/) for Python dependency management
- An ESP32 board supported by the Arduino IDE
- A 4×4 matrix keypad and three LEDs with suitable resistors
- The Arduino `Keypad` library
- A Wi-Fi network accessible to both the ESP32 and the computer running the API

## Set up and run the API

From the repository root, install the Python dependencies:

```bash
uv sync
```

Start the development server so it is reachable from other devices on your local network:

```bash
uv run fastapi dev main.py --host 0.0.0.0 --port 8000
```

FastAPI’s interactive API documentation is available at `http://localhost:8000/docs` on the server computer.

Add a test code using the API:

```bash
curl -X POST "http://localhost:8000/create-access-codes/" \
  -H "Content-Type: application/json" \
  -d '{"owner":"Test user","password":1234}'
```

The API should return the created record. With the server running and the ESP32 configured, enter `1234` on the keypad and press `#` to test the flow.

## Configure and upload the ESP32 sketch

1. Create a local `secrets.h` beside `main_sketch.ino`. This file is ignored by Git; do not commit real credentials.

   ```cpp
   #pragma once

   const char* ssid = "YOUR_WIFI_NAME";
   const char* password = "YOUR_WIFI_PASSWORD";
   const char* url = "http://YOUR_SERVER_LAN_IP:8000/read-access-codes/";
   ```

2. Replace the placeholders with your Wi-Fi details and the server computer’s LAN IP address. Do not use `localhost` or `127.0.0.1` for the server URL: those addresses would refer to the ESP32 itself.
3. Confirm that the computer’s firewall permits connections to port `8000` from the ESP32.
4. Open the sketch in the Arduino IDE, select the correct ESP32 board and port, and upload it.
5. Open the serial monitor at `9600` baud to view connection and request status.

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/` | Returns a basic server response. |
| `POST` | `/create-access-codes/` | Adds an access-code record. |
| `GET` | `/read-access-codes/` | Lists records, with optional `offset` and `limit` query parameters. |
| `GET` | `/read-access-codes/{password}` | Looks up a record by its numeric password; returns `404` if no record matches. |

## Limitations and possible improvements

This is a learning project, not a complete, production-ready security system. Important limitations include:

- **Passwords are stored as plain numeric values** in SQLite. Use an appropriate password-hashing approach and avoid treating a short PIN as a strong password.
- **The API has no authentication or authorization.** Anyone who can reach it may be able to create codes or read the list of stored codes.
- **The list endpoint returns access-code records**, including their passwords. It should not be exposed as-is.
- **Communication uses plain HTTP.** Requests, including the code in the URL, are not encrypted and may be exposed through network traffic or logs.
- **The code is printed to the serial monitor** when submitted.
- **There is no meaningful input policy** for keypad length or allowed characters. The API uses an integer password, while the keypad can enter other characters.
- **There is no rate limiting, lockout, or audit trail** to help prevent or detect repeated guesses.
- **Network errors and rejected codes both produce the yellow LED indication**, so the user cannot distinguish them.
- **The firmware waits indefinitely for Wi-Fi** and uses blocking delays while an LED is on.
- **No physical lock actuator or tamper protection is implemented.** The LEDs only indicate the server’s response.
- **Secrets and database files need careful handling.** Keep real Wi-Fi credentials and access-code data out of source control; rotate credentials if they were ever exposed.

Possible next steps include stricter input validation on both the device and API, protecting or removing sensitive API responses, adding authentication and encrypted transport, adding attempt limits and useful error handling, and designing and testing a safe actuator-control mechanism.

## Note from developer

The README file was generated by AI from human prompt.
