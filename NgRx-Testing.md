# Test Container

## Component Template

```html
<!-- completed-tasks-page.component.html -->
<app-search
  [searchText]="viewSearchQuery$ | async"
  (search)="viewSearch($event)"
></app-search>
```

## Test code

### Body

```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { ReactiveFormsModule } from '@angular/forms';
import { NoopAnimationsModule } from '@angular/platform-browser/animations';

import { MockStore, provideMockStore } from '@ngrx/store/testing';

import {
  CompletedTaskListComponent,
  SearchComponent,
} from '@app/completed-tasks/components';
import { CompletedTasksPageComponent } from '@app/completed-tasks/containers';
import { MaterialModule } from '@app/material';
import { CompletedTasksPageActions } from '@app/root-store/tasks-store/actions';
import {
  taskFeatureKey,
  TaskState,
} from '@app/root-store/tasks-store/reducers';

import { cold } from 'jasmine-marbles';

fdescribe('example01-' + CompletedTasksPageComponent.name, () => {
  let component: CompletedTasksPageComponent;
  let fixture: ComponentFixture<CompletedTasksPageComponent>;
  let store: MockStore;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [
        NoopAnimationsModule,
        MaterialModule,
        ReactiveFormsModule,
        // RouterTestingModule,
      ],
      providers: [provideMockStore()],
      declarations: [
        CompletedTasksPageComponent,
        SearchComponent,
        CompletedTaskListComponent,
      ],
    });

    fixture = TestBed.createComponent(CompletedTasksPageComponent);
    store = TestBed.inject(MockStore);

    spyOn(store, 'dispatch');
    component = fixture.componentInstance;
  });

  // it(....)
});
```

### Dispatch of action from component method

```ts
// completed-tasks-page.component.spec.ts

it('should dispatch a CompletedTasksPageActions.search action on search', () => {
  const $event = 'search term';
  const action = CompletedTasksPageActions.search({ query: $event });

  component.viewSearch($event);

  expect(mockStore.dispatch).toHaveBeenCalledWith(action);
});
```

### Component observable prpoerty

```ts
it('should have query', () => {
  const expected = cold('(a|)', { a: 'query-text' });
  expect(component.viewSearchQuery$).toBeObservable(expected);
});
```
