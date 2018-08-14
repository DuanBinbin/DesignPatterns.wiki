# Definition

Provide a unified interface to a set of interfaces in a subsystem.Facade defines a high-level interface that makes the subsystem eaiser to use.

为子系统定义一组统一的接口，这个高级的接口会让子系统更容易被使用。

# Participants

The classes and objects participating in this pattern are:

## Facade (MortgageApplication)

- knows which subsystem classes are responsible for a request.
- delegates client requests to appropriate subsystem objects.

## Subsystem classes (Bank, Credit, Loan)

- implement subsystem functionality.
- handle work assigned by the Facade object.
- have no knowledge of the facade and keep no reference to it.

# Structure

# Summarize

## Benefit

## Defect

## Applicable Situations

## Compare