# Entertainment Labor Relations

Smart contract system that enables union coordination, contract management, crew staffing, and grievance resolution for entertainment labor relations.

## Core Functionality

Manages union-employer contracts with full lifecycle tracking from registration through resolution. Handles crew assignments with individual worker records, role tracking, and daily rates. Provides grievance filing and resolution workflow with immutable audit trails for labor compliance.

## Key Features

- **Contract Management**: Register and track union-employer labor agreements
- **Crew Staffing**: Assign workers to contracts with role and rate specifications
- **Grievance Processing**: File and resolve labor disputes on-chain
- **Status Tracking**: Maintain assignment and contract status through lifecycle
- **Compliance Records**: All transactions recorded for labor law compliance

## Technical Design

Implements principal-based access control for secure worker and employer records. Uses separate maps for contracts, crew assignments, and grievances to maintain clean data separation and enable efficient querying of labor relations data.
