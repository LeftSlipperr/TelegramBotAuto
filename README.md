# Telegram Car Listings Bot and API

A learning project combining Telegram bot code with a REST API for people and car records.

## Components

- Bot — Telegram Bot API client and update handler
- TelegramBot.Api — ASP.NET Core API with person and car endpoints
- TelegramBot.App — service contracts, DTOs, mapping, and validation
- TelegramBot.Data — EF Core context, storage, and migrations
- TelegramBot.Domain — person and car entities

## Technology

- C# / .NET 8
- Telegram.Bot
- ASP.NET Core Web API
- Entity Framework Core and PostgreSQL
- FluentValidation, AutoMapper, Swagger

## Security and setup

The bot reads its token from the TELEGRAM_BOT_TOKEN environment variable. Set it locally before starting the bot; never commit a token.

Database registration is currently commented out in TelegramBot.Api/Program.cs. Configure a local connection string and complete the dependency-injection setup before expecting persistence to work. Review the source and migration configuration before running.

This is a work-in-progress educational project. Do not use real personal data.