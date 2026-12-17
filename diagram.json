
import network, time, json, math, random
import urequests, ntptime, dht
from machine import Pin, ADC

WIFI_SSID, WIFI_PASS = "Wokwi-GUEST", ""
FIREBASE_URL = "https://rayen-boulsema-default-rtdb.europe-west1.firebasedatabase.app"
DEVICE_ID = "ESP32_SERRE_01"
PERIOD_S = 3         
SIM_MODE = True       


T_MAX, T_MIN, H_MAX = 35.0, 10.0, 85.0
SOIL_ON, SOIL_OFF = 30.0, 45.0    

dht_s = dht.DHT22(Pin(4))
soil_adc = ADC(Pin(34)); soil_adc.atten(ADC.ATTN_11DB)
ldr_adc = ADC(Pin(35));  ldr_adc.atten(ADC.ATTN_11DB)
door = Pin(18, Pin.IN, Pin.PULL_UP)       
led_alert, led_pump = Pin(2, Pin.OUT), Pin(5, Pin.OUT)
pump_on = False

def wifi_connect():
    wlan = network.WLAN(network.STA_IF); wlan.active(True)
    print("[WIFI] Connexion en cours...")
    wlan.connect(WIFI_SSID, WIFI_PASS)
    while not wlan.isconnected():
        time.sleep(0.3)
    print("[WIFI] Connecte ! IP :", wlan.ifconfig()[0])
    try:
        ntptime.settime()
    except Exception:
        print("[NTP] Echec, horodatage local")

def unix_ts():
    return time.time() + 946684800  

def clamp(v, lo=0.0, hi=100.0):
    return max(lo, min(hi, v))

def read_sensors():
   
    dht_s.measure()
    t, h = dht_s.temperature(), dht_s.humidity()
    cycle = (time.ticks_ms() / 1000 % 240) / 240         
    sun = max(0.0, math.sin(2 * math.pi * (cycle - 0.25)))  
    soil = soil_adc.read() / 4095 * 100
    light = ldr_adc.read() / 4095 * 100
    if SIM_MODE:
        t += 4 * math.sin(2 * math.pi * (cycle - 0.30)) + random.uniform(-0.3, 0.3)
        h = clamp(h - 8 * math.sin(2 * math.pi * (cycle - 0.30)) + random.uniform(-1, 1))
        light = clamp(light * (0.15 + 0.85 * sun) + random.uniform(-1, 1))
        soil = clamp(soil + random.uniform(-0.5, 0.5))
    return round(t, 1), round(h, 1), round(soil, 1), round(light, 1)

def local_logic(t, h, soil):
   
    global pump_on
    if soil < SOIL_ON: pump_on = True
    elif soil > SOIL_OFF: pump_on = False
    led_pump.value(pump_on)
    alerts = []
    if t > T_MAX: alerts.append("TEMP_HAUTE")
    if t < T_MIN: alerts.append("TEMP_BASSE")
    if h > H_MAX: alerts.append("HUM_HAUTE")
    if soil < 15: alerts.append("SOL_TRES_SEC")
    led_alert.value(1 if alerts else 0)
    return ("ALERTE" if alerts else "OK"), alerts

def send(payload):
    body = json.dumps(payload)
    try:
        r = urequests.put(FIREBASE_URL + "/greenhouse/live.json", data=body)
        code = r.status_code; r.close()
        r = urequests.post(FIREBASE_URL + "/greenhouse/history.json", data=body); r.close()
        print("[FIREBASE] OK" if code == 200 else "[FIREBASE] Erreur HTTP %d" % code)
    except Exception as e:
        print("[FIREBASE] Erreur :", e)

def main():
    print("=" * 40, "\nSerre Intelligente - Firebase\n" + "=" * 40)
    wifi_connect()
    while True:
        payload = {"device_id": DEVICE_ID, "timestamp": unix_ts(), "sensors": None,
                   "actuators": {"pump": pump_on, "alert_led": bool(led_alert.value())},
                   "door_open": door.value() == 0, "alerts": [], "status": "OK"}
        try:
            t, h, soil, light = read_sensors()
            status, alerts = local_logic(t, h, soil)
            payload.update(status=status, alerts=alerts, actuators={"pump": pump_on, "alert_led": bool(alerts)},
                           sensors={"temperature_c": t, "humidity_pct": h, "soil_moisture_pct": soil, "light_pct": light})
        except OSError:
            print("[CAPTEUR] Erreur de lecture")
            payload["status"] = "ERREUR"; led_alert.value(1)
        print("[DATA]", json.dumps(payload))
        send(payload)
        time.sleep(PERIOD_S)

main()

