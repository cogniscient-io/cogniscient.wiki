# External Agent SDK Documentation

## Overview
This document provides guidelines and tools for developing external agents that can integrate with the Universal Control System (UCS). External agents are services that run separately from the main UCS application but can be dynamically registered and managed by the system.

## Table of Contents
1. [Getting Started](#getting-started)
2. [Base External Agent](#base-external-agent)
3. [Creating Your First External Agent](#creating-your-first-external-agent)
4. [Registration Process](#registration-process)
5. [API Contract](#api-contract)
6. [Best Practices](#best-practices)
7. [Examples](#examples)

## Getting Started

### Prerequisites
- Python 3.8+
- FastAPI
- uvicorn
- The UCS system for registration

### Installation
To get started, install the required dependencies:

```bash
pip install fastapi uvicorn
```

## Base External Agent

The `BaseExternalAgent` class provides a foundation for creating external agents. It handles:
- HTTP server setup using FastAPI
- Standard endpoints (health check, root info)
- Dynamic method routing
- Registration information generation
- Logging

### Key Methods

#### `__init__(self, name, version, description, host, port, methods)`
Initialize the external agent with basic metadata.

Parameters:
- `name` (str): Name of the agent
- `version` (str): Version of the agent (default: "1.0.0")
- `description` (str): Description of the agent's functionality
- `host` (str): Host address for the agent's API server (default: "0.0.0.0")
- `port` (int): Port for the agent's API server (default: 8001)
- `methods` (dict): Dictionary of available methods with their metadata

#### `register_method(self, name, description, parameters)`
Register a method with the agent to make it available for remote calls.

Parameters:
- `name` (str): Name of the method
- `description` (str): Description of what the method does
- `parameters` (dict): Dictionary describing the parameters the method accepts

#### `run(self, host, port)`
Run the external agent server synchronously.

Parameters:
- `host` (str): Host address to run the server on (optional)
- `port` (int): Port to run the server on (optional)

#### `run_async(self, host, port)`
Run the external agent server asynchronously.

Parameters:
- `host` (str): Host address to run the server on (optional)
- `port` (int): Port to run the server on (optional)

#### `get_registration_info(self, endpoint_url, authentication, health_check_url)`
Get the registration information needed to register this agent with UCS.

Parameters:
- `endpoint_url` (str): The base URL where this agent is hosted
- `authentication` (dict): Authentication configuration if required
- `health_check_url` (str): Custom health check URL (optional)

## Creating Your First External Agent

To create an external agent, inherit from `BaseExternalAgent` and implement your specific methods:

```python
from src.agents.base_external_agent import BaseExternalAgent
import requests

class WeatherAgent(BaseExternalAgent):
    def __init__(self):
        super().__init__(
            name="WeatherAgent",
            version="1.0.0",
            description="An agent that retrieves weather information"
        )
        
        # Register the methods this agent supports
        self.register_method(
            "get_weather", 
            description="Get current weather for a location", 
            parameters={
                "city": {"type": "string", "description": "City name", "required": True},
                "country_code": {"type": "string", "description": "Country code", "required": True}
            }
        )
    
    def get_weather(self, city: str, country_code: str) -> dict:
        """Get current weather for a location."""
        # Implementation would make API calls to weather service
        return {
            "city": city,
            "country": country_code,
            "temperature": 22.5,
            "description": "Partly cloudy"
        }

if __name__ == "__main__":
    agent = WeatherAgent()
    agent.run()
```

## Registration Process

Once your external agent is running, you need to register it with the UCS system using the REST API:

### 1. Get Registration Info
Use the `get_registration_info` method to get the required registration information:

```python
agent = YourAgent()
registration_info = agent.get_registration_info(
    endpoint_url="http://your-agent-host:port"
)
```

### 2. Register with UCS
Make a POST request to the registration endpoint:

```bash
curl -X POST "http://ucs-host:9001/api/agents/external/register" \
     -H "Authorization: Bearer your-api-key" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "YourAgent",
       "description": "Your agent description",
       "version": "1.0.0",
       "endpoint_url": "http://your-agent-host:port",
       "methods": {
         "your_method": {
           "description": "Description of your method",
           "parameters": {}
         }
       }
     }'
```

## API Contract

External agents must implement the following API contract:

### Endpoints

- `GET /` - Return agent metadata (name, version, description, methods)
- `GET /health` - Return health status of the agent
- `POST /{method_name}` - Execute the specified method with provided parameters

### Request Format

When UCS calls a method on your external agent, it will send a POST request with the following format:
```json
{
  "a": 10,
  "b": 20
}
```

### Response Format

Your agent should return a response in one of these formats:

Success:
```json
{
  "status": "success",
  "result": { "your": "result" }
}
```

Error:
```json
{
  "status": "error",
  "message": "Error description"
}
```

## Best Practices

1. **Error Handling**: Always wrap method calls in try-catch blocks and return appropriate error responses
2. **Logging**: Use the provided logger to track important events and errors
3. **Async Operations**: Use async/await for I/O-bound operations to improve performance
4. **Method Naming**: Use clear, descriptive names for your methods
5. **Parameter Validation**: Validate input parameters to prevent errors
6. **Security**: Implement proper authentication if your agent handles sensitive data

## Examples

See `SimpleMathAgent` in `base_external_agent.py` for a complete example implementation.