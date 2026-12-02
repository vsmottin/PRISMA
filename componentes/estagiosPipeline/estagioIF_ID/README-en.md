[Português](README.md) | [Español](README-es.md) | English

# IF/ID Pipeline Register

The **estagioIF_ID** register sits between the Instruction Fetch (IF) stage and the Instruction Decode (ID) stage.

**Main function:**
During a cycle, it receives the raw instruction from `memInstrucoes` and its corresponding address (`PC`). On the falling edge of the clock, it stores this data and provides it to the ID stage, ensuring that the decoder can evaluate a stable copy of the fetched instruction while the `PC` advances to the next instruction.
