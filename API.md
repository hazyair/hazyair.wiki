<a name="Hazyair"></a>

## Hazyair ⇐ <code>EventEmitter</code>
Class implementing the interface to the Hazyair monitoring tool.

**Kind**: global class  
**Extends**: <code>EventEmitter</code>  

* [Hazyair](#Hazyair) ⇐ <code>EventEmitter</code>
    * [new Hazyair(configuration)](#new_Hazyair_new)
    * [.start()](#Hazyair+start)
    * [.listen(options, optional)](#Hazyair+listen) ⇒ <code>Promise</code>
    * [.close(optinal)](#Hazyair+close) ⇒ <code>Promise</code>

<a name="new_Hazyair_new"></a>

### new Hazyair(configuration)
Create a Hazyair instance.


| Param | Type | Description |
| --- | --- | --- |
| configuration | <code>config</code> | array [ {parameter: ('dust'|'temperature'|'pressure'|'humidity'), model: ..., persistent: (true|false), options: {... } }, ...]. |

<a name="Hazyair+start"></a>

### hazyair.start()
Start monitoring of the specified parameter(s).

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  
**Emits**: <code>Hazyair#event:dust.</code>, <code>Hazyair#event:temperature.</code>, <code>Hazyair#event:pressure.</code>, <code>Hazyair#event:humidity.</code>  
**Example**  
```js
hazyair.start()
```
<a name="Hazyair+listen"></a>

### hazyair.listen(options, optional) ⇒ <code>Promise</code>
Start http web service.

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  
**Returns**: <code>Promise</code> - Promise objects.  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Object</code> | passed to the [http server](https://nodejs.org/api/net.html#net_server_listen). |
| optional | <code>function</code> | callback passed to the [http server](https://nodejs.org/api/net.html#net_server_listen). |

**Example**  
```js
hazyair.listen({
    port: 8081
}).then(() => {
    // web service started
});
```
<a name="Hazyair+close"></a>

### hazyair.close(optinal) ⇒ <code>Promise</code>
Close http web server and access to the databases if required.

**Kind**: instance method of [<code>Hazyair</code>](#Hazyair)  
**Returns**: <code>Promise</code> - Promise object.  

| Param | Type | Description |
| --- | --- | --- |
| optinal | <code>function</code> | callback function executed when action is completed. |

**Example**  
```js
hazyair.clase().then(() => {
    // Hazyair closed
});
```
