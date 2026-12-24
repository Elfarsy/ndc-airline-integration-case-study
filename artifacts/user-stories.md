# User Stories

Generic examples written for this portfolio.

## US-01: Confirm the price before booking

**As a** travel agent, **I want** the price confirmed before I book, **so that** I never charge a customer the wrong amount.

```gherkin
Scenario: Price is unchanged
  Given I selected a valid offer
  When the airline confirms the same total
  Then I can continue to booking

Scenario: Price has changed
  Given I selected a valid offer
  When the airline returns a different total
  Then I see the old total, the new total and the difference
  And no order is created until I accept

Scenario: Offer has expired
  Given my selected offer has expired
  When I try to continue
  Then I am told it expired
  And I can search again with the same criteria
```

## US-02: Handle a timeout during booking

**As a** travel agent, **I want** a clear status when the airline does not respond, **so that** I do not book twice.

```gherkin
Scenario: Airline does not respond
  Given I confirmed a booking
  When no response arrives within the configured time
  Then the order is shown as "Pending confirmation"
  And the Book button is disabled for this offer
  And the system checks the order status before any new attempt

Scenario: Order is found later
  Given an order is pending confirmation
  When the status check finds it at the airline
  Then the order becomes "Confirmed"
  And I see the airline reference
```

## US-03: Cancel one passenger

**As a** travel agent, **I want** to cancel one passenger on a shared booking, **so that** the others can still travel.

```gherkin
Scenario: Airline supports partial cancellation
  Given a confirmed order with three passengers
  When I choose one passenger to cancel
  Then I see the penalty and refund before confirming
  And the other two passengers stay confirmed

Scenario: Airline does not support partial cancellation
  Given the airline only supports full cancellation
  When I open the cancellation screen
  Then partial cancellation is disabled
  And I see the reason
```

## US-04: Manage supplier credentials

**As a** supplier manager, **I want** to manage each airline's credentials in one place, **so that** a change does not need a release.

```gherkin
Scenario: Update credentials
  Given I have the supplier manager permission
  When I save new credentials
  Then the connection is tested before they become active
  And the saved secret is never displayed again
  And the change is recorded with my name and the time

Scenario: Connection test fails
  When the connection test fails
  Then the previous credentials stay active
  And I see why the test failed
```
