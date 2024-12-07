```ts
// service-to-inject.ts
import { Injectable } from '@angular/core';

@Injectable()
export class ServiceToInject {
  //
  property_1 = 10;

  public method_1(arg: string) {
    return 'method1-' + arg;
  }

  public method_2(arg: string) {
    return 'method2-' + arg;
  }
}
```

```ts
// service-to-test.ts
import { inject, Injectable } from '@angular/core';

import { ServiceToInject } from './service-to-inject';

@Injectable()
export class ServiceToTest {
  //
  serviceToInject = inject(ServiceToInject);

  public methodToTest() {
    return this.serviceToInject.method_1('6');
  }
}
```

```ts
// service-to-test.spec.ts
import { TestBed } from '@angular/core/testing';

import { describe, expect, it, jest } from '@jest/globals';

import { ServiceToInject } from './service-to-inject';
import { ServiceToTest } from './service-to-test';

describe('Service Tests', () => {
  //
  it('unmocked methodToTest should return `method1-6`', () => {
    //
    TestBed.configureTestingModule({
      providers: [ServiceToTest, ServiceToInject],
    });

    const service = TestBed.inject(ServiceToTest);

    expect(service.methodToTest()).toBe('method1-6');
  });

  it('untyped mock', () => {
    //
    const mockedServiceToInject = {
      method_1: jest.fn(), // << Not type safe
    };

    mockedServiceToInject.method_1.mockReturnValue('KKKK');

    TestBed.configureTestingModule({
      providers: [
        ServiceToTest,
        { provide: ServiceToInject, useValue: mockedServiceToInject },
      ],
    });

    const service = TestBed.inject(ServiceToTest);

    expect(service.methodToTest()).toBe('KKKK');
    expect(mockedServiceToInject.method_1).toHaveBeenCalledTimes(1);
  });

  it('typed using jest.Mocked', () => {
    //
    const mockedServiceToInject: jest.Mocked<ServiceToInject> = {
      property_1: 4,
      method_1: jest.fn(),
      method_2: jest.fn(),
    };

    mockedServiceToInject.method_1.mockReturnValue('KKKK');

    TestBed.configureTestingModule({
      providers: [
        ServiceToTest,
        { provide: ServiceToInject, useValue: mockedServiceToInject },
      ],
    });

    const service = TestBed.inject(ServiceToTest);

    expect(service.methodToTest()).toBe('KKKK');
    expect(mockedServiceToInject.method_1).toHaveBeenCalledTimes(1);
  });
});
```

```ts
// service-to-test-auto.spec.ts

import { TestBed } from '@angular/core/testing';

import { describe, expect, it, jest } from '@jest/globals';

import { ServiceToInject } from './service-to-inject';
import { ServiceToTest } from './service-to-test';

jest.mock('./service-to-inject');

describe('Service Tests', () => {
  //
  it('typed using jest.mocked', () => {
    //
    const mockedServiceToInject = jest.mocked(new ServiceToInject());

    mockedServiceToInject.method_1.mockReturnValue('KKKK');

    TestBed.configureTestingModule({
      providers: [
        ServiceToTest,
        { provide: ServiceToInject, useValue: mockedServiceToInject },
      ],
    });

    const service = TestBed.inject(ServiceToTest);

    expect(service.methodToTest()).toBe('KKKK');
    expect(mockedServiceToInject.method_1).toHaveBeenCalledTimes(1);
  });
});
```
