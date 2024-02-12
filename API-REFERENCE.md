# API Documentation

## Overview

This document outlines the available endpoints, request methods, and expected responses for the API. The API is designed to manage and retrieve statistical data, including Docker statistics.

## Endpoints

### Statistics

#### Get All Statistics

- **Method:** GET
- **Endpoint:** `/`
- **Query Parameters:**
  - `from` (optional): UNIX timestamp specifying the start of the time range.
  - `to` (optional): UNIX timestamp specifying the end of the time range.
- **Success Response:** `200 OK` with JSON body containing an array of statistics.
- **Error Response:** `500 Internal Server Error` with error message.
- **Description:** Retrieves statistics within an optional time range.

#### Delete All Statistics

- **Method:** DELETE
- **Endpoint:** `/`
- **Success Response:** `200 OK` with JSON body indicating the result of the deletion.
- **Error Response:** `500 Internal Server Error` with error message.
- **Description:** Deletes all statistics from the database.

### Docker Statistics

#### Get All Docker Statistics

- **Method:** GET
- **Endpoint:** `/docker`
- **Query Parameters:**
  - `from` (optional): UNIX timestamp specifying the start of the time range.
  - `to` (optional): UNIX timestamp specifying the end of the time range.
- **Success Response:** `200 OK` with JSON body containing an array of Docker statistics.
- **Error Response:** `500 Internal Server Error` with error message.
- **Description:** Retrieves Docker statistics within an optional time range.

#### Delete All Docker Statistics

- **Method:** DELETE
- **Endpoint:** `/docker`
- **Success Response:** `200 OK` with JSON body indicating the result of the deletion.
- **Error Response:** `500 Internal Server Error` with error message.
- **Description:** Deletes all Docker statistics from the database.

## Error Handling

All endpoints return a `500 Internal Server Error` status code in the event of a server error. The response body will contain a JSON object with a `message` key providing details about the error.

## Data Models

### Statistics

The Statistics model includes fields relevant to the statistical data being stored. (Include field descriptions here if available.)

### DockerStats

The DockerStats model is similar to the Statistics model but is specifically for Docker-related statistics. (Include field descriptions here if available.)
