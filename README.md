Modified IEEE 123 bus test system

A modified IEEE 123-bus test system modeled in OpenDSS.

1. The line configurations were replaced with their transposed equivalents with zero shunt capacitance. Configuration 12, characterized by a high resistance-to-reactance ratio, was used to obtain the symmetric impedance matrix for the original three-phase line sections, while Configurations 7-11 were used to obtain the symmetric impedance matrix for the original two-phase and single-phase line sections.
2. The switches connecting buses 13-152, 18-135, 60-160, and 97-197 were closed, while all remaining switches were open. Each closed switch was modeled as a 0.1-kft Configuration-12 line segment between the corresponding pair of buses.
