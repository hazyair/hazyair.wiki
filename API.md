<a name="Hazyair"></a>

## Hazyair ⇐ <code>EventEmitter</code>
Class implementing the interface to the Hazyair monitoring tool.

**Kind**: global class  
**Extends**: <code>EventEmitter</code>  

* [Hazyair](#Hazyair) ⇐ <code>EventEmitter</code>
    * [new Hazyair(config)](#new_Hazyair_new)
    * [.thingspeak(config)](#Hazyair+thingspeak)
    * [.dweet(config)](#Hazyair+dweet)
    * [.start()](#Hazyair+start)
    * [.listen(options, [callback])](#Hazyair+listen) ⇒ <code>Promise</code>
    * [.close([callback])](#Hazyair+close) ⇒ <code>Promise</code>

<a name="new_Hazyair_new"></a>

### new Hazyair(config)
Create a Hazyair instance.


| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | <code>[ { parameter: ('dust'\|'temperature'\|'pressure'\|'humidity'), model: ..., persistent: (true\|false), options: {... } }, ...]</code> |

**Example**  
```js
let hazyair = new Hazyair([{
    parameter: 'dust',
    model: 'PMS7003',
    persistent: true,
    options: {
        device: '/dev/serial0'
    }
}]);
```
<a name="Hazyair+thingspeak"></a>

### hazyair.thingspeak(config)
Send all sensors data to the [ThingSpeak™](https://thingspeak.com) service once they are available.

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | <code>{ api_key: ..., parameters: { (dust\|temperature\|pressure\|humidity): ({...: 'field1', ...}\|('field1'\|...)) } } }</code> |

**Example**  
```js
hazyair.thingspeak({
    api_key: 'XXXXXXXXXXXXXXXX',
    parameters: {
        dust: {
            concentration_pm10_normal: 'field1'
        }
    }
});
```
<a name="Hazyair+dweet"></a>

### hazyair.dweet(config)
Send all sensors data to the [dweet.io](https://dweet.io) service once they are available.

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  

| Param | Type | Description |
| --- | --- | --- |
| config | <code>Object</code> | <code>{ thing: ..., (key: ...,) parameters: { (dust\|temperature\|pressure\|humidity): ({...: ..., ...}\|(...)) } } }</code> |

**Example**  
```js
hazyair.dweet({
    thing: 'XXXXXXXXXXXXXXXX',
    parameters: {
        dust: {
            concentration_pm10_normal: 'PM10'
        }
    }
});
```
<a name="Hazyair+start"></a>

### hazyair.start()
Start monitoring of the specified parameter(s).

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  
**Emits**: <code>Hazyair#event:dust</code>, <code>Hazyair#event:temperature</code>, <code>Hazyair#event:pressure</code>, <code>Hazyair#event:humidity</code>  
**Example**  
```js
hazyair.start()
```
<a name="Hazyair+listen"></a>

### hazyair.listen(options, [callback]) ⇒ <code>Promise</code>
Start http web service.

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  
**Returns**: <code>Promise</code> - Promise object  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| options | <code>Object</code> |  | passed to the [http server](https://nodejs.org/api/net.html#net_server_listen) |
| [callback] | <code>function</code> | <code></code> | function passed to the [http server](https://nodejs.org/api/net.html#net_server_listen) |

**Example**  
```js
hazyair.listen({
    port: 8081
}).then(() => {
    // web service started
});
```
<a name="Hazyair+close"></a>

### hazyair.close([callback]) ⇒ <code>Promise</code>
Close http web server and access to the databases if required.

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  
**Returns**: <code>Promise</code> - Promise object  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [callback] | <code>function</code> | <code></code> | function executed when action is completed |

**Example**  
```js
hazyair.close().then(() => {
    // hazyair closed
});
```
