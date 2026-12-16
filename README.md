# Mock-Auth-DAC

# # # About
An mock discretionary access control system with onboard authentication

DAC implemented via access control lists (ACLs), implemented as linked lists

Accounts are managed through an LMhash-style implementation, with authentication handled through a remote challenge-response implementation

# # # Purpose
Expanded off of a school project, with the goal of learning how to implement encryption algorithms and challenge-response authentication in order to learn more regarding how they work. Also to visualize how encryption rounds work in AES/DES, and how different methods of challenge-response can be used to create a more secure system.

# # # Usage
TBD...

# # # Goals
Initial setup
- implement base LMhash functionality with DES encryption
- implement base challenge-response authentication with a 64-bit secret value
- implement DAC through an access control matrix using ACLs
- file input: users in a text file (for testing/access control users)

Future goals
- Implement AES256 for password encryption
- Possibly move away from LM-hash 
- consider other methods of challenge response
