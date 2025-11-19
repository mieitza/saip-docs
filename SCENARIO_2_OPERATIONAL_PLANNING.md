# Demo Scenario 2: Operational Planning with Geospatial Intelligence

**Duration**: 12-15 minutes
**Difficulty**: Intermediate
**Services Used**: Geospatial, Agents, RAG, Workflow Builder

## Overview

This scenario demonstrates how operational planners use the platform to conduct mission planning with real-time geospatial intelligence. It showcases signal localization, geofencing, threat analysis, and AI-assisted planning.

## Storyline

**Context**: Your team needs to conduct a reconnaissance operation in an urban area. Multiple RF signals have been detected, and you need to:
1. Localize and identify signal sources
2. Assess operational risks
3. Plan infiltration and exfiltration routes
4. Set up security perimeters

## Prerequisites

- Platform deployed with synthetic data
- Geospatial service with 4 signal sources loaded
- Geofences configured

## Demo Script

### Part 1: Geospatial Intelligence Gathering (5 minutes)

**Open**: Geospatial Studio (http://localhost:3002)

#### Step 1: View Operational Area
```
Talking Points:
"This is our geospatial intelligence dashboard. We've detected several
RF signals in the Washington DC metro area that require investigation."
```

**Action**:
- Navigate to Geospatial Studio
- Show the map centered on DC area
- Point out the 4 sensor stations (marked in blue)

**Expected View**:
```
Map Display:
- Sensor locations: 4 blue markers
- Signal sources: 4 colored markers (status-dependent)
- Geofences: 3 circular overlays (Capitol, Pentagon, White House)
- Zoom level: 12 (city view)
```

**Key Feature**: Real-time geospatial visualization

#### Step 2: Examine Signal Sources
```
Talking Points:
"We've localized 4 different RF emitters using TDOA - Time Difference
of Arrival - from our sensor network. Let me show you each one."
```

**Action**:
- Click on "Signal Sources" panel
- Select "RF Emitter Alpha" (2.4 GHz)

**Expected Display**:
```
SIGNAL SOURCE: RF EMITTER ALPHA

Frequency: 2.4 GHz
Type: WiFi
Status: Active
Confidence: 95%

Localized Position:
  Latitude: 38.9072°N
  Longitude: 77.0369°W
  Accuracy: ±8.5 meters

TDOA Measurements:
  Sensor 001 → 002: 2.34μs
  Sensor 001 → 003: -1.87μs
  Sensor 001 → 004: 0.92μs
  Sensor 002 → 003: -4.21μs

First Detected: 2024-01-15 14:23:17 UTC
Last Updated: 2024-01-15 14:45:33 UTC

Classification: Commercial
Threat Level: LOW
```

**Highlight**:
- Sub-10 meter accuracy
- Multi-sensor triangulation
- Real-time updates
- Automatic threat assessment

#### Step 3: Analyze Unknown Source
```
Talking Points:
"Now here's something more interesting - an unidentified RF source
at 3.2 GHz. Let's investigate this one."
```

**Action**:
- Select "Unknown Source Delta"
- Show detailed information panel
- Click "Analyze Signal Pattern"

**Expected Display**:
```
SIGNAL SOURCE: UNKNOWN SOURCE DELTA

Frequency: 3.2 GHz
Type: UNKNOWN ⚠️
Status: Active
Confidence: 87%

Localized Position:
  Latitude: 38.8800°N
  Longitude: 77.1000°W
  Accuracy: ±12.3 meters

Signal Characteristics:
  Bandwidth: 20 MHz
  Power: -65 dBm (estimated)
  Modulation: Unknown
  Pattern: Intermittent (15s on, 45s off)

Threat Assessment:
  ⚠️ MEDIUM - Unidentified source requires investigation
  - Non-standard frequency
  - Intermittent pattern suggests intentional use
  - Location near sensitive infrastructure

Recommended Actions:
  1. Deploy field team for visual confirmation
  2. Conduct signals intelligence collection
  3. Establish electronic warfare monitoring
```

**Key Feature**: AI-powered threat assessment

#### Step 4: Check Geofence Violations
```
Talking Points:
"We've established security perimeters around high-value areas.
Let's check if any signals are violating these zones."
```

**Action**:
- Switch to "Geofences" tab
- Show 3 geofences on map
- Click "Check Violations"

**Expected Output**:
```
GEOFENCE MONITORING

Active Geofences: 3

1. Capitol Security Zone
   Radius: 1000m
   Status: ✅ No violations
   Monitored signals: 0 inside zone

2. Pentagon Perimeter
   Radius: 1500m
   Status: ⚠️ 1 signal detected
   Signal: "Communication Source Bravo" (Cellular tower)
   Note: Known authorized infrastructure

3. White House Area
   Radius: 500m
   Status: ✅ No violations
   Monitored signals: 0 inside zone

Alert Rules:
- New signal in restricted zone → Immediate alert
- Known signal moves → Medium priority
- Signal power increase → Low priority
```

**Key Feature**: Automated geofence monitoring and alerting

### Part 2: AI-Assisted Mission Planning (5 minutes)

**Open**: Agent Studio (http://localhost:3000)

#### Step 5: Consult Operational Planner
```
Talking Points:
"Now let's bring in our AI operational planner to help design the mission.
This agent specializes in tactical planning and risk assessment."
```

**Action**:
- Navigate to Agent Studio
- Select "Operational Planner" agent
- Start new session

**Key Feature**: Domain-specific AI assistance

#### Step 6: Request Mission Plan
```
Talking Points:
"I'll provide the agent with our intelligence and ask for a mission plan."
```

**Query**:
```
I need to plan a reconnaissance mission to investigate the unknown RF source
at coordinates 38.8800°N, 77.1000°W. We have a 4-person team available.

Current intelligence:
- Unknown 3.2 GHz emitter, intermittent pattern
- Urban environment, medium population density
- 3 authorized sensor stations within 2km
- Multiple geofenced areas nearby

Provide a detailed mission plan including approach routes, timing, and
contingency procedures.
```

**Expected Response**:
```
RECONNAISSANCE MISSION PLAN
Objective: Investigate unknown RF source
Target Location: 38.8800°N, 77.1000°W

MISSION OVERVIEW
Operation: SIGINT reconnaissance
Duration: 6-8 hours (including prep and debrief)
Team Size: 4 personnel
Risk Level: MEDIUM

TEAM COMPOSITION
- Team Leader (TL): Command and control
- SIGINT Specialist (SS): RF detection and analysis
- Security Element (SE): Overwatch and security
- Communications (COMMS): Coordination with TOC

PHASES OF OPERATION

Phase 1: Planning and Preparation (2 hours)
- Intelligence review
- Equipment check
- Route planning
- Rehearsals
- Weather assessment

Phase 2: Infiltration (1 hour)
Recommended Approach:
- Route: Northern approach via residential streets
- Method: Civilian vehicles, blended appearance
- Timing: 0700-0800 (morning rush hour for cover)
- Checkpoints: 3 waypoints, 10-minute intervals

Primary Route:
  Start → 38.8900, -77.1100 → 38.8850, -77.1050 → Target

Alternate Route (if compromised):
  Start → 38.8920, -77.1080 → 38.8840, -77.1020 → Target

Phase 3: On-Site Operations (2-3 hours)
Observation Post (OP) Location:
- Position: 38.8810°N, 77.1015°W (150m from target)
- Provides visual and RF collection capability
- Covered and concealed position
- Multiple egress routes

Collection Requirements:
1. Visual identification of antenna/equipment
2. RF signal analysis (frequency, modulation, power)
3. Pattern of life (activity schedule)
4. Photographic documentation
5. Electromagnetic signature

Equipment Required:
- RF spectrum analyzer (1-6 GHz)
- Directional antenna
- GPS with precision positioning
- Long-range camera (300mm lens)
- Secure communications
- Counter-surveillance detection

Phase 4: Exfiltration (30 minutes)
- Alternate route from infiltration
- Rally points every 500m
- Emergency extraction plan via vehicle
- Decontamination/sanitization check

RISK ANALYSIS

High Risks:
1. Detection by local security/police
   Mitigation: Civilian appearance, have cover story prepared
2. Hostile surveillance detection
   Mitigation: Counter-surveillance procedures, security element

Medium Risks:
1. Equipment failure
   Mitigation: Redundant systems, backup equipment
2. Weather degradation
   Mitigation: Monitor forecast, have postponement plan

Low Risks:
1. Traffic delays
   Mitigation: Multiple routes, buffer time

CONTINGENCY PLANS

If Compromised:
- Break contact immediately
- Execute alternate exfiltration route
- Rally at primary EP: 38.8920, -77.1120
- Sterilize equipment of sensitive data

If Target is Mobile:
- Track direction of movement
- Coordinate with sensor network for tracking
- Do not pursue if outside operational area

Medical Emergency:
- Immediate extraction via vehicle
- Nearest hospital: George Washington University Hospital
- Casualty evacuation plan established

COMMUNICATIONS PLAN

Primary: Encrypted radio (frequency hopping)
Alternate: Satellite phone
Emergency: Pre-positioned cell phones (burner)

Check-in Schedule:
- Every 30 minutes during movement
- Every 15 minutes on target
- Immediate on any significant finding

EXPECTED OUTCOMES

Success Criteria:
✓ Positive identification of RF source
✓ Technical characterization complete
✓ Photos and documentation obtained
✓ Team safely extracted

Intelligence Products:
- SIGINT collection report
- Photographic intelligence
- Technical analysis of emitter
- Threat assessment update

Follow-up Actions:
- Based on findings, may recommend:
  * Continued monitoring
  * Electronic warfare countermeasures
  * Law enforcement notification (if illegal operation)
  * Passive monitoring only

AUTHORIZATION REQUIRED
- Mission Commander approval
- Legal review (surveillance laws)
- Coordination with local authorities (if required)

Timeline: Mission can execute within 24 hours of approval
```

**Highlight**:
- Detailed tactical planning
- Risk assessment
- Contingency planning
- Professional military format

#### Step 7: Follow-Up on Equipment
```
Talking Points:
"The agent can provide more detail on any aspect of the plan."
```

**Follow-up**: "What specific RF detection equipment should we bring, and what readings should we collect?"

**Expected Response**:
```
SIGINT COLLECTION EQUIPMENT REQUIREMENTS

PRIMARY EQUIPMENT

1. Spectrum Analyzer
   Recommended: RSASPEC-3000 or equivalent
   - Frequency range: 1 MHz - 6 GHz (covers target)
   - Resolution bandwidth: 1 Hz - 10 MHz
   - Dynamic range: >70 dB
   - Portable battery operation: 4+ hours

   Settings for Target:
   - Center frequency: 3.2 GHz
   - Span: 100 MHz (3.15-3.25 GHz)
   - RBW: 100 kHz
   - Sweep time: 100 ms

2. Directional Antenna
   Recommended: Log-periodic or Yagi
   - Frequency: 2-6 GHz
   - Gain: 10-15 dBi
   - Beamwidth: 40-60 degrees
   - Allows bearing determination

3. GPS Receiver
   Military-grade precision (SAASM capable)
   - Accuracy: <3 meters
   - Records exact collection location
   - Timestamps all measurements

READINGS TO COLLECT

Critical Parameters:
1. Center Frequency (±1 kHz accuracy)
2. Bandwidth (3 dB bandwidth)
3. Power level (dBm)
4. Modulation type (AM/FM/PSK/QAM/etc.)
5. Duty cycle (on time vs off time)

Time-based Analysis:
- Record spectrum over 60-minute period
- Capture on/off pattern (currently 15s on, 45s off)
- Note any variations in pattern
- Check for frequency hopping

Bearing Information:
- Take 3-5 bearings from different locations
- Use directional antenna
- Record signal strength at each bearing
- Triangulate to confirm TDOA position

Additional Intel:
- Any visible antennas (type, orientation, height)
- Building/structure description
- Associated activity (people, vehicles)
- Other RF sources in area (interference)

DATA COLLECTION FORMAT

For each observation period, record:
[Timestamp] [Frequency] [Power] [Bandwidth] [Modulation] [Notes]

Example:
2024-01-15 08:15:34 | 3.2015 GHz | -58 dBm | 18 MHz | Unknown | Signal ON
2024-01-15 08:15:49 | No signal | N/A | N/A | N/A | Signal OFF (15s duration)

Store all data encrypted on collection device.
Transfer to TOC via secure channel upon return.
```

**Key Feature**: Technical expertise and detailed guidance

### Part 3: Workflow Automation (3 minutes)

**Open**: Workflow Builder (http://localhost:3003)

#### Step 8: Create Automated Workflow
```
Talking Points:
"We can automate this entire intelligence cycle so that future signals
are automatically detected, assessed, and routed for action."
```

**Action**:
- Navigate to Workflow Builder
- Click "Create New Workflow"
- Name it "Signal Detection and Assessment"

**Workflow Steps**:
```
1. [Trigger] New Signal Detected
   ↓
2. [Geospatial] Localize with TDOA
   ↓
3. [Decision] Is accuracy < 20m?
   ↓ Yes
4. [Geospatial] Check Geofence Violations
   ↓
5. [Agent] Threat Assessment (Intel Analyst)
   ↓
6. [Decision] Threat Level > MEDIUM?
   ↓ Yes
7. [Agent] Mission Planning (Operational Planner)
   ↓
8. [Notification] Alert Command Staff
   ↓
9. [RAG] Create Intelligence Report
```

**Expected Visual**:
- Flowchart with nodes and connectors
- Color-coded by service (blue: geo, green: agent, orange: decision)
- Real-time status indicators

**Action**:
- Click "Save Workflow"
- Click "Activate"

**Key Feature**: Multi-service workflow orchestration

#### Step 9: Test Workflow
```
Talking Points:
"Let's simulate a new signal detection and watch the workflow execute."
```

**Action**:
- Click "Test Workflow"
- Simulate new signal at: 38.8900°N, 77.0950°W, 4.5 GHz
- Watch workflow execute in real-time

**Expected Output**:
```
WORKFLOW EXECUTION: Signal Detection and Assessment

[08:45:12] ✓ Trigger activated: New signal detected
[08:45:13] ✓ TDOA localization complete: 38.8900°N, 77.0950°W (±9.2m)
[08:45:13] ✓ Accuracy check: PASS (9.2m < 20m)
[08:45:14] ✓ Geofence check: No violations
[08:45:16] ⚙ Threat assessment in progress...
[08:45:22] ✓ Threat Level: LOW (Commercial WiFi 5GHz)
[08:45:22] ℹ Mission planning skipped (threat < MEDIUM)
[08:45:23] ✓ Intelligence report generated
[08:45:23] ✓ Workflow complete (11 seconds)

Result: Signal identified as commercial 5GHz WiFi router.
No action required. Added to monitoring list.
```

**Key Feature**: Automated decision-making and routing

### Part 4: Integration with RAG (2 minutes)

**Open**: RAG Studio (http://localhost:3001)

#### Step 10: Document Mission Intelligence
```
Talking Points:
"All of this intelligence gets documented and added to our knowledge base
for future reference and analysis."
```

**Action**:
- Navigate to RAG Studio
- Select "Military Intelligence Database"
- Click "Recent Documents"
- Show newly created "Signal Investigation Report"

**Expected Document**:
```
SIGNAL INVESTIGATION REPORT
Classification: SECRET

Date: 2024-01-15
Location: Washington DC Metro Area
Signal ID: UNKNOWN-DELTA-001

SUMMARY
Unidentified RF emitter detected at 3.2 GHz with intermittent transmission
pattern. Localized to urban area using TDOA from 4-sensor network.
Mission planned for investigation.

TECHNICAL DETAILS
- Frequency: 3.2 GHz ±5 MHz
- Pattern: 15 seconds ON, 45 seconds OFF
- Estimated power: -65 dBm
- Location accuracy: ±12.3 meters

MISSION STATUS
Reconnaissance mission planned with 4-person team. Execution pending
command approval. Expected timeline: 24-48 hours.

RECOMMENDATION
Conduct on-site investigation to identify source and assess threat level.
```

**Action**:
- Run query: "What signals have we investigated this month?"
- Show how RAG returns this document along with context

**Key Feature**: Automatic intelligence documentation and retrieval

## Key Metrics to Highlight

| Capability | Performance | Industry Standard |
|------------|-------------|-------------------|
| Localization Accuracy | <10 meters | 50-100 meters |
| Detection to Assessment | <30 seconds | 1-24 hours |
| Mission Plan Generation | 2 minutes | 4-8 hours |
| Workflow Automation | Fully automated | Manual process |
| Intelligence Documentation | Automatic | Manual reporting |

## Technical Features Demonstrated

✅ **Geospatial Service**:
- TDOA-based localization
- Multi-sensor triangulation
- Sub-10m accuracy
- Real-time tracking
- Geofence monitoring
- 3D visualization

✅ **Agent Orchestrator**:
- Operational Planner agent
- Tactical mission planning
- Risk assessment
- Contingency planning

✅ **Workflow Builder**:
- Multi-service orchestration
- Automated decision trees
- Real-time execution monitoring
- Event-driven triggers

✅ **RAG Service**:
- Automatic documentation
- Intelligence archival
- Historical analysis

## Common Questions & Answers

**Q: How accurate is TDOA localization?**
A: Typically 5-15 meters with 4+ sensors. Accuracy improves with more sensors and depends on geometry.

**Q: Can you track moving sources?**
A: Yes, the system updates positions in near real-time as new measurements arrive. Typical update rate is 1-5 seconds.

**Q: What types of signals can you detect?**
A: Any RF emission from 100 MHz to 6 GHz. This includes WiFi, cellular, radar, radio communications, and unknown sources.

**Q: How do you handle sensor failures?**
A: Minimum 3 sensors needed for 2D localization. System continues operating with reduced accuracy if sensors fail.

**Q: Can workflows call external systems?**
A: Yes, workflows can integrate with webhooks, APIs, SIEM systems, and other external tools.

## Troubleshooting

**Issue**: Signal sources not appearing on map
- Check geospatial service is running
- Verify synthetic data was loaded
- Refresh browser page

**Issue**: Low localization accuracy
- Need at least 3 sensors with good geometry
- Check sensor positions are accurate
- Verify time synchronization across sensors

**Issue**: Workflow not executing
- Check all required services are running
- Verify workflow is activated
- Review execution logs

## Variations

**For Technical Audience**:
- Explain TDOA algorithms
- Show sensor network architecture
- Demonstrate API integrations
- Discuss scalability (100s of sensors)

**For Military/Intel Audience**:
- Focus on operational workflows
- Emphasize decision speed
- Show classification handling
- Discuss deployment scenarios

**For Leadership**:
- Highlight efficiency gains
- Show cost savings
- Demonstrate force multiplication
- Present ROI metrics

## Next Steps

After this demo, guide audience to:
1. **Scenario 3**: Security testing and red team operations
2. **Scenario 4**: Multi-agent collaboration
3. Custom workflow design workshop
4. Integration with existing systems

## Files Referenced

- Agents: Operational Planner, Intel Analyst
- Signal Sources: All 4 synthetic sources
- Geofences: Capitol, Pentagon, White House
- Knowledge Base: Military Intelligence Database

---

**Demo prepared by**: Sentinel AIP Team
**Last updated**: 2024
**Version**: 1.0
