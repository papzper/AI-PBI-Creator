# Example: from a feature idea to a backlog-ready PBI

> Illustrative example with fictional data. The agent answers in Thai by default (see `prompts/instruction.md`); this example is shown in English.

## 1. Input from the Product Owner

> We run a B2B ordering app for restaurant customers. Customers keep calling our sales team to ask where their order is. Add order status tracking.
>
> **Write the PBI details to standard.**

## 2. Features and PBIs proposed by the agent

**Feature: Order Status Tracking**

| # | PBI (User Story) | Est. Dev / QA |
| --- | --- | --- |
| 1 | As a customer, I want to see a list of my recent orders with their current status | 2d / 1d |
| 2 | As a customer, I want to open an order and see its status timeline | 2d / 1d |
| 3 | As a customer, I want a notification when my order is out for delivery | 2d / 1d |
| 4 | As an admin, I want to manage the status labels shown to customers (master data) | 1d / 0.5d |

Each PBI is capped at **3 days** (2 days dev + 1 day QA).

## 3. Full detail for PBI 1

**[Order Tracking][Customer] View recent orders with status**

**Product metric**
- Time/manual operations reduction: calls to sales about order status
- Engagement: % of active customers who open the order list each week

**Goal**
- Cut "where is my order?" calls by **40%** within 2 months of release
- **60%** of active customers use the order list at least once a week

**Persona**
- Restaurant purchasing staff who place and receive orders

**Requirement**
- Show the customer's orders from the last 30 days, newest first
- Each row shows order number, order date, total and current status
- Status comes from the order service API; cache for 60 seconds

**User flow**
1. Customer signs in → Home
2. Taps **My Orders**
3. Sees the list of recent orders with status badges
4. Taps an order to open its detail (PBI 2)

**Acceptance criteria**

| # | Case | Given / When | Expected result | Expected message |
| --- | --- | --- | --- | --- |
| 1 | Success | Customer has orders in the last 30 days and opens My Orders | Orders are listed newest first with number, date, total and status | – |
| 2 | Success | An order's status changes | The list shows the new status within 60 seconds | – |
| 3 | Success | Customer has more than 20 orders | The first 20 load; more load on scroll | – |
| 4 | Success | Customer taps an order | Order detail opens | – |
| 5 | Alternative | Customer has no orders in the last 30 days | Empty state is shown with a button to place an order | "No orders in the last 30 days" |
| 6 | Alternative | Order service is unavailable | The last cached list is shown with a warning | "Status may be out of date. Pull to refresh." |
| 7 | Alternative | No internet connection | An error state with a retry button is shown | "No connection. Please try again." |
| 8 | Alternative | Session has expired | Customer is sent to sign in, then back to My Orders | "Please sign in again" |

## 4. Follow-up the agent offers

> Would you like me to break these PBIs into tasks and estimate them?

If yes, the agent asks for the number of Software Engineers and QA Engineers, then builds a task table (front-end and back-end) and a sprint-by-sprint plan.
