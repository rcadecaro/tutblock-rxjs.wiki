Um Subject é similar a um Observable. Você pode se inscrever em um Subject da mesma forma que você faria em Observables. Similarmente existem métodos next(), error() e complete() nos subjects.

A diferença é o multicast nos SUbjects. O Observable é unicast por padrão. 

"Unicasting means that each subscribed observer owns an independent execution of the Observable."

***

import * as Rx from "rxjs";

const observable = Rx.Observable.create((observer) => {
    observer.next(Math.random());
});

// subscription 1
observable.subscribe((data) => {
  console.log(data); // 0.24957144215097515 (random number)
});

// subscription 2
observable.subscribe((data) => {
   console.log(data); // 0.004617340049055896 (random number)
});


***
import * as Rx from "rxjs";

const observable = Rx.Observable.create((observer) => {
    observer.next(Math.random());
});

const subject = new Rx.Subject();

// subscriber 1
subject.subscribe((data) => {
    console.log(data); // 0.24957144215097515 (random number)
});

// subscriber 2
subject.subscribe((data) => {
    console.log(data); // 0.24957144215097515 (random number)
});

observable.subscribe(subject);