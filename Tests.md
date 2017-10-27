Tests have been created using jasmine and can be seen by opening SpecRunner.html which is located in the test folder. To modify or add to the tests use ControllerSpec.js also located in the test folder. 

```
describe('toggle all', function () {
        beforeEach(function () {
            let todos = [{id: 1, title: 'my todo 1', completed: false},
                {id: 2, title: 'my todo 2', completed: false}];
            setUpModel(todos);
            subject.setView('');
            view.trigger('toggleAll', {completed: true});

		});
		it('should toggle all todos to completed', function () {
            expect(model.update).toHaveBeenCalledWith(1, {completed: true}, jasmine.any(Function));
            expect(model.update).toHaveBeenCalledWith(2, {completed: true}, jasmine.any(Function));

        });

		it('should update the view', function () {
            expect(view.render).toHaveBeenCalledWith('elementComplete', {id:1, completed: true});
            expect(view.render).toHaveBeenCalledWith('elementComplete', {id:2, completed: true});

        });
	});

```