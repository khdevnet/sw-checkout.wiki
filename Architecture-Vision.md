<table>
<tr>
  <td>Document status</td><td>DRAFT</td>
</tr>
<tr>
  <td>Document owner</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
<tr>
  <td>Designer</td><td><a href="https://github.com/khdevnet">Anton Shcherbyna</a></td>
</tr>
</table>

## High Level Architecture Vision
#### Web Api 
![Web Api Architecture Vision](https://github.com/khdevnet/sw-checkout/blob/master/docs/images/WebApiArchitectureVision.png)

#### Message handler 
![Message handler Architecture Vision](https://github.com/khdevnet/sw-checkout/blob/master/docs/images/MessageHandlerArchitectureVision.png)

#### Read storage synchronizer
![Read storage synchronizer Architecture Vision](https://github.com/khdevnet/sw-checkout/blob/master/docs/images/ReadStorageSynchronizerArchitectureVision.png)

## Components
* Web Api
* [Process order queue](http://localhost:8080/#/queues/%2F/processorder)
* Message Handler
* [Database Scheme](https://github.com/khdevnet/sw-checkout/wiki/Checkout-Database-Scheme)

## Contracts
* [HTTP REST API](https://github.com/khdevnet/sw-checkout/wiki/HTTP-Rest-API-Specification)
* [Read HTTP REST API](https://github.com/khdevnet/sw-checkout/wiki/Read-Rest-API-Specification)
* [Create Order Command](https://github.com/khdevnet/sw-checkout/wiki/Order-Messages#create-order-message)
* Update Order Command
* Complete Order Command

### Frameworks & Architecture Styles
  * [CQRS Architecture](https://martinfowler.com/bliki/CQRS.html)
  * [Onion Architecture](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)