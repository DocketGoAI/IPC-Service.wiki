
# Indian Penal Code (IPC) REST API Service


## Endpoints
The API has the following endpoints:

### /sections
This endpoint returns a list of all sections in the IPC, with each section represented as an object with the following properties:

- section_number: The number of the section.
- section_name: The name of the section.
- description: A brief description of the section.

### /sections/<section_number>
This endpoint returns information about a specific section of the IPC, specified by the section_number parameter. The response includes the following properties:

- section_number: The number of the section.
- section_name: The name of the section.
- description: A brief description of the section.
- details: A more detailed explanation of the section.

### /offences
This endpoint returns a list of all offences in the IPC, with each offence represented as an object with the following properties:

- offence_number: The number of the offence.
- offence_name: The name of the offence.
- section_number: The section number of the IPC that the offence falls under.
- description: A brief description of the offence.

### /offences/<offence_number>
This endpoint returns information about a specific offence of the IPC, specified by the offence_number parameter. The response includes the following properties:

- offence_number: The number of the offence.
- offence_name: The name of the offence.
- section_number: The section number of the IPC that the offence falls under.
- description: A brief description of the offence.
- details: A more detailed explanation of the offence.
