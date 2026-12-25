
# LedgerMatch

## Project Overview

LedgerMatch is a Payment Reconciliation and
Exception Management API developed using
ASP.NET Core Web API.

It compares internal payment records with
settlement records received from payment providers.

## Problem Statement

Manual payment reconciliation is time-consuming
and can result in missed settlements, duplicate
records and incorrect amounts.

LedgerMatch automates this comparison process.

## Features

1. Create payment batches.
2. Record expected payments.
3. Import settlement records using CSV.
4. Reconcile expected and actual payments.
5. Identify payment discrepancies.
6. Resolve exceptions with a reason.
7. Generate reconciliation summaries.

## Reconciliation Outcomes

- Matched
- AmountMismatch
- CurrencyMismatch
- MissingPayment
- MissingSettlement

## Technology Stack

- C#
- .NET 8
- ASP.NET Core Web API
- SQL Server
- Entity Framework Core 8
- CsvHelper
- xUnit
- Docker
- GitHub Actions

## Architecture

- Domain
- Application
- Infrastructure
- API

## Project Objective

Build a reliable and testable backend application
demonstrating payment reconciliation, validation,
database transactions and exception management.

## Disclaimer

This is an independent portfolio project.
All demonstration data is fictional.
