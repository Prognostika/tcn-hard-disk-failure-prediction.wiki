# SMART Attributes Selection

- Last Modified: 2024-05-13
- Author: Phill Weston

## Metrics Used

| SMART | Feature Selected | Attribute Name | Description |
| --- | --- | --- | --- |
| 1 | Yes | Raw read error rate | Rate of hardware read errors that occur when reading data from a disk. |
| 3 | No | Spin-up time | Average time (in milliseconds) of spindle spin up from zero RPM to fully operational. |
| 5 | Yes | Reallocated sectors count | Count of bad sectors that have been found and reallocated. A hard drive which has had a reallocation is very likely to fail in the immediate months. |
| 7 | Yes | Seek error rate | Rate of seek errors of the magnetic heads, due to partial failure in the mechanical positioning system. |
| 9 | Yes | Power-on hours | Count of hours in power-on state. |
| 12 | Yes | Power cycle count | Count of full hard drive power on/off cycles. |
| 183 | Yes | SATA downshift error count | Count of errors in communication between the drive and the host controller. |
| 184 | Yes | End-to-end error | Count of errors in communication between the drive and the host controller. |
| 187 | Yes | Reported uncorrectable errors | Count of errors that could not be recovered using hardware ECC (Error-Correcting Code), a type of memory used to correct data corruption errors. |
| 188 | No | Command timeout | Count of aborted operations due to hard drive timeout. |
| 189 | Yes | High fly writes | Count of times the recording head "flies" outside its normal operating range. |
| 190 | No | Temperature difference | Difference between current hard drive temperature and optimal temperature of 100°C. |
| 193 | Yes | Load cycle count | Count of load/unload cycles into head landing zone position. |
| 197 | Yes | Current pending sectors count | Count of bad sectors that have been found and waiting to be reallocated, because of unrecoverable read errors. |
| 198 | Yes | Offline uncorrectable sectors count | Total count of uncorrectable errors when reading/writing a sector, indicating defects of the disk surface or problems in the mechanical subsystem. |
| 199 | Yes | UltraDMA CRC error rate | Count of errors in data transfer via the interface cable as determined by the CRC (Cyclic Redundancy Check). |

## Description of Selected Metrics

1. **1 - Raw Read Error Rate**
   - This metric quantifies the rate at which the hard drive encounters errors when reading data from the disk surface. It’s an indicator of the physical condition of the disk, where a higher value may suggest a deterioration in disk quality, potentially leading to data loss.

2. **5 - Reallocated Sectors Count**
   - This count reflects the number of sectors on the disk that have been identified as defective and subsequently replaced with spare sectors from the reserve pool. Frequent reallocations can be a precursor to drive failure, as they indicate significant wear or damage to the disk surface.

3. **7 - Seek Error Rate**
   - This rate measures the frequency of errors encountered by the drive's head when trying to reach a specific area of the disk. These errors are often due to mechanical failures within the drive’s moving components or external shocks and vibrations affecting the drive's precise operations.

4. **9 - Power-On Hours**
   - This value records the cumulative number of hours the hard drive has been active. It is used to estimate the age of the drive and assess its wear level, helping predict end-of-life by comparing against typical lifespan estimates for the drive model.

5. **12 - Power Cycle Count**
   - This count logs the number of times the hard drive has been powered up and down. Frequent power cycles can stress the mechanical components of the drive, especially the spindle motor and bearings, reducing the overall lifespan of the device.

6. **183 - SATA Downshift Error Count**
   - This metric tracks the number of times the SATA interface has downshifted from a higher to a lower speed due to errors in data transmission. Persistent errors in downshifting can indicate issues with either the drive’s controller or the SATA cable quality.

7. **184 - End-to-End Error**
   - This error count monitors the data integrity as data is transferred internally between the drive's buffer and its host. Errors here can imply issues with the drive's internal processing or hardware malfunctions that could compromise data integrity.

8. **187 - Reported Uncorrectable Errors**
   - This feature logs the number of errors that could not be fixed using the hardware's error-correcting code. It’s a critical measure of a drive’s ability to maintain data integrity, with high values suggesting a risk of data loss.

9. **193 - Load Cycle Count**
   - This count tracks how often the drive's heads are loaded into the read/write position. Excessive loading and unloading can accelerate wear on the head and the drive medium, potentially leading to drive failure.

10. **197 - Current Pending Sectors Count**
    - This value reports the number of unstable sectors that have yet to be reallocated. Sectors awaiting reallocation can cause data read/write errors and may eventually be marked as bad, affecting data retrieval and overall system performance.

11. **198 - Offline Uncorrectable Sectors Count**
    - This count reflects the number of sectors that failed during offline operations (such as during more intensive scans) and could not be corrected. It indicates problems with the disk surface or with the read/write heads.

12. **199 - UltraDMA CRC Error Rate**
    - This measures the frequency of cyclic redundancy check (CRC) errors during Ultra DMA mode. These errors are usually due to problems with the drive interface or data cable issues and can significantly affect data transfer reliability and speed.
