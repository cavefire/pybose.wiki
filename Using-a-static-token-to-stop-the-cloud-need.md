# Use a token forever with a static time

The tokens issued by the Bose cloud are only valid for 8 hours. After that, a new token must be fetched from the cloud.

The speaker checks the token against its own clock. If the speaker's clock always shows a time inside the token's valid period, the token never expires for that speaker. You fetch a token once, save it, and freeze the speaker's clock at a time inside that token's valid period.

To freeze the clock you run [static-ntp-server](https://github.com/cavefire/static-ntp-server). It is an NTP server that gives your speaker a fixed time and every other device on the network the real time.

## What you need

* A machine on your network that can run the NTP server: Home Assistant (as an add-on) or any Linux machine.
* A DNS server you control (your router, Pi-hole, AdGuard Home, ...), or a router that can redirect traffic.
* A fixed IP address for the speaker. Set a DHCP reservation in your router. The NTP server recognizes the speaker by its IP address.

## 1. Fetch and save a token

### With the Home Assistant integration

Add the speaker in the [Home Assistant integration](https://github.com/cavefire/Bose-Homeassistant) and choose **Use a static token**, then **Sign in once to obtain a token**. Your email address and password are only used for this one sign-in and are not stored.

The integration then shows when the token is valid, for example from `2026-12-13 15:10:20 CET` to `2026-12-13 23:10:20 CET`. These times are in Home Assistant's time zone. The NTP server needs UTC, so convert them: `15:10:20 CET` is `14:10:20` UTC. Pick a time a few minutes after the start, for example `2026-12-13T14:15:20`.

Copy the token JSON the integration shows and keep it. With it you can add the speaker again later through **Use a static token** and **Enter the token JSON**, without signing in. This only works while the speaker's clock is set to the static time; otherwise the speaker rejects the token.

### With Python

Sign in once with this script. It saves the token and prints a time inside its valid period:

```python
import base64
import json
from datetime import datetime, timezone

from pybose import BoseAuth

auth = BoseAuth()
token = auth.getControlToken("you@example.com", "your password")

with open("bose_token.json", "w") as f:
    json.dump(token, f)

payload = token["access_token"].split(".")[1]
claims = json.loads(base64.urlsafe_b64decode(payload + "=" * (-len(payload) % 4)))
static_time = datetime.fromtimestamp(claims["iat"] + 300, timezone.utc)

print("Valid until:", datetime.fromtimestamp(claims["exp"], timezone.utc))
print("Static time:", static_time.strftime("%Y-%m-%dT%H:%M:%S"))
```

The static time is 5 minutes after the token was issued, in UTC. Any time between `iat` and `exp` works.

## 2. Run the NTP server

Set the static time from step 1 and the speaker's IP address. You can run the server in either of these ways:

**Home Assistant add-on:** add `https://github.com/cavefire/static-ntp-server` under **Settings -> Add-ons -> Add-on Store -> (dots in the title bar) -> Repositories**, install **Static NTP Server** and configure it:

```yaml
time: '2026-12-13T14:15:20'
clients:
  - 192.168.1.50
upstream_server: 0.pool.ntp.org
port: 123
```

**Standalone:**

```bash
sns --time 2026-12-13T14:15:20 -c 192.168.1.50
```

If you have more than one speaker, add each of them as a client. Each speaker needs its own saved token, and the static time must be inside the valid period of every token.

## 3. Send the speaker's NTP requests to your server

The speaker uses the following NTP servers:

* 0.bose.pool.ntp.org
* 1.bose.pool.ntp.org
* 0.pool.ntp.org
* time.nist.gov

In your DNS server, resolve all four names to the IP address of the machine that runs the NTP server. This also affects your other devices that use these names. That is fine, because the NTP server gives every device except the speaker the real time.

If you can't override DNS, redirect UDP port 123 from the speaker's IP address to the NTP server in your router (destination NAT).

Restart the speaker (unplug it for a few seconds) so it fetches the time again. The NTP server logs every request it answers with the static time, so its log shows whether the speaker uses it.

## 4. Use the saved token in pybose

You can skip this step if you use the Home Assistant integration. It already uses the token.

Load the saved token instead of signing in:

```python
import json

from pybose import BoseAuth, BoseSpeaker

with open("bose_token.json") as f:
    token = json.load(f)

auth = BoseAuth()
auth.set_access_token(token["access_token"], token["refresh_token"], token["bose_person_id"])

speaker = BoseSpeaker(bose_auth=auth, host="192.168.1.50", device_id="your-device-GUID")
await speaker.connect()
```

Don't call `getControlToken()`, `is_token_valid()` or `do_token_refresh()` with this token. They check the token against your computer's real clock and will try to fetch a new one from the cloud.

## Things to know

* The speaker's clock is frozen. Anything on the speaker that depends on the current time shows the static time.
* Anyone who has the saved token can control the speaker from your network for as long as this setup runs. Keep the token JSON private.
* To go back to normal, remove the DNS entries (or the redirect) and restart the speaker.
