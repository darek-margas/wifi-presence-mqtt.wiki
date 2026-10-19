The state topics are plain text, so an `mqtt in` node needs no JSON parsing for the
common cases. The repository has an importable example:
[examples/node-red-flow.json](https://github.com/darek-margas/wifi-presence-mqtt/blob/main/examples/node-red-flow.json)
(Menu → Import → paste). Set its broker node to your broker.

## Someone arrives or leaves

`mqtt in` on `wifi-presence/device/alice_phone/state` (output: a UTF-8 string), then a
`switch` on `msg.payload`: `home` → arriving actions, `not_home` → leaving actions.
`unknown` (no access point readable) goes to neither, so nothing fires during an outage.

Because the topic is retained, the flow also gets the current state when Node-RED
starts. To act only on changes, add an `rbc` (filter) node set to "block unless value
changes", or use the events below.

## Everyone away

`mqtt in` on `wifi-presence/device/+/state`, then a `function` node:

```js
const people = context.get("people") || {};
people[msg.topic.split("/")[2]] = msg.payload;
context.set("people", people);
const states = Object.values(people);
if (states.includes("unknown")) return null;          // don't decide during an outage
msg.payload = states.includes("home") ? "someone home" : "everyone away";
return msg;
```

followed by an `rbc` node so it only passes changes.

## Which room

`mqtt in` on `wifi-presence/device/+/access_point`: `msg.topic` says whose
(`wifi-presence/device/alice_phone/access_point`), `msg.payload` which access point
(empty while away). For the area name instead, use
`wifi-presence/device/+/attributes` with output "a parsed JSON object" and read
`msg.payload.area`.

## Events

`mqtt in` on `wifi-presence/event`, output "a parsed JSON object": `msg.payload.event`
is `arrived`, `left` or `roamed`, with `device`, `name`, `access_point`, `from` (for
roams) and `at`. Events are not retained, so nothing replays when Node-RED restarts.

## Access point down

`mqtt in` on `wifi-presence/ap/+/state`: `offline` when an access point couldn't be read
in the last poll; its `attributes` topic holds the `error`.
