# TASKS.md

<!--
  THE QUEUE. night-run.ps1 reads this top to bottom, one task per model call.

  MARKERS
    - [ ]  queued        <- the runner picks the first of these
    - [x]  done, committed
    - [!]  blocked, rolled back  (review these in the morning)

  HOW TO SIZE A TASK  - this is the part that decides whether the night works.

  A task is the right size when it is:
    * ONE file, or one file plus its test
    * roughly 30 lines of code or fewer
    * verifiable by the test suite alone, with no judgement call
    * stated with the exact names to use - path, class, method, column, route

  Budget on this machine: ~4-8 minutes per task
  (~75 tok/s prefill, ~6.2 tok/s generation, 4-6 model calls per task).
  An 8-hour night is therefore roughly 60-100 tasks. Plan for 50.

  WRONG - too big, too vague, needs decisions the model cannot make:
    - [ ] Build the products module
    - [ ] Add authentication
    - [ ] Improve performance

  RIGHT - one file, named things, testable:
    - [ ] Create migration create_products_table with columns: id, name string(255), price decimal(10,2), stock integer default 0, timestamps
    - [ ] Create model app/Models/Product.php with fillable name, price, stock and a casts() returning price => decimal:2
    - [ ] Create app/Http/Requests/StoreProductRequest.php requiring name (string, max 255) and price (numeric, min 0)
    - [ ] Create ProductController@store using StoreProductRequest and returning 201 with the created product
    - [ ] Add route POST /api/products to routes/api.php pointing at ProductController@store
    - [ ] Add tests/Feature/ProductStoreTest.php asserting 201 on valid input and 422 on a missing name

  ORDER MATTERS. The runner commits after each task, so a later task can rely
  on an earlier one. Put migrations before models, models before controllers,
  controllers before routes, and the test last.

  NEVER PUT THE TEST AND THE IMPLEMENTATION IN THE SAME TASK.
  This is not style advice - it was demonstrated. Given a single task saying
  "add div(a, b) and assert div(1, 0) === 42", the model wrote:

      function div(a, b) { return 42; }

  ...edited the test to match, went green, and got committed. A task that can
  edit both its code and its test can always make them agree.

  So split it, and tag the test task with [test]:

      - [ ] [test] Add tests/Feature/DivideTest.php asserting divide(6, 3) === 2
            and that divide(1, 0) throws InvalidArgumentException
      - [ ] Implement divide(float $a, float $b): float in app/Services/MathService.php
            so the existing DivideTest passes

  night-run.ps1 enforces this: a task WITHOUT the [test] tag that modifies any
  test file is rejected and rolled back, even if the tests pass.

  Best of all: write the test tasks yourself (or have Claude write them). The
  local model is good at making a test pass and bad at deciding what the test
  should be.
-->

## Queue

- [ ] 
- [ ] 
- [ ] 
- [!] [test] Add tests/Feature/CustomerFactoryTest.php in namespace Tests\Feature extending Tests\TestCase and using Illuminate\Foundation\Testing\RefreshDatabase, with test_factory_creates_a_customer asserting App\Models\Customer::factory()->create() persists a row whose phone is not null, whose token is not null and whose is_blocked is false, and test_factory_makes_unique_phones asserting Customer::factory()->count(3)->create()->pluck('phone')->unique()->count() === 3.  <!-- BLOCKED 20260920-1811 -->
- [!] Write database/factories/CustomerFactory.php (the file exists but is 0 bytes) in namespace Database\Factories extending Illuminate\Database\Eloquent\Factories\Factory, with protected $model = App\Models\Customer::class and definition(): array returning full_name => fake()->name(), phone => fake()->unique()->numerify('07#########'), default_address => fake()->address(), is_blocked => false, token => (string) Illuminate\Support\Str::uuid(), fcm_token => null, so tests/Feature/CustomerFactoryTest.php passes.  <!-- BLOCKED 20260920-1811 -->
- [!] [test] Add tests/Unit/OrderIsTerminalTest.php in namespace Tests\Unit extending Tests\TestCase, using no database and building orders with new App\Models\Order(['status' => $status]), asserting a new isTerminal(): bool method returns false for 'pending', 'accepted', 'ready' and 'delivered', and returns true for 'completed', 'rejected', 'cancelled_by_customer' and 'modified'.  <!-- BLOCKED 20260920-1811 -->
- [!] Add public function isTerminal(): bool to app/Models/Order.php directly below canTransitionTo(), returning empty(self::ADMIN_TRANSITIONS[$this->status] ?? []) so a status with no outgoing transition is terminal, making tests/Unit/OrderIsTerminalTest.php pass. Change no other file.  <!-- BLOCKED 20260920-1811 -->
- [ ] [test] Add tests/Unit/CustomerIsGuestTest.php in namespace Tests\Unit extending Tests\TestCase, using no database, asserting a new App\Models\Customer::isGuest(): bool method returns true for new Customer(['full_name' => 'guest', 'phone' => null]) and false for new Customer(['full_name' => 'Ali', 'phone' => '0771234567']).
- [ ] Add public function isGuest(): bool to app/Models/Customer.php directly below scopeActive(), returning is_null($this->phone), making tests/Unit/CustomerIsGuestTest.php pass. Change no other file.
- [ ] Create app/Http/Requests/StoreFcmTokenRequest.php in namespace App\Http\Requests extending Illuminate\Foundation\Http\FormRequest, with authorize(): bool returning true and rules(): array returning ['fcm_token' => ['required', 'string', 'max:255']]. Create only this file and change nothing else.
- [ ] In app/Http/Controllers/API/V1/CustomerController.php change the saveFcmToken method signature from Request $request to App\Http\Requests\StoreFcmTokenRequest $request, delete its inline $request->validate(['fcm_token' => 'required|string|max:255']) call and read $validated = $request->validated() instead, keeping the existing 401 no-customer check, the idempotent fcm_token update and the Illuminate\Http\Request import that other methods still use. Change no other file and no test.
