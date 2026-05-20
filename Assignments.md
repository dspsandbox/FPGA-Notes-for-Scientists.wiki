
## 1. FPGA Pendulum Waves (Digital IO)
We are going to implement a digital version of the beautiful [Pendulum Waves Experiment](https://www.youtube.com/watch?v=yVkdfJ9PkRQ&t=0s&ab_channel=HarvardNaturalSciencesLectureDemonstrations).

1. Extend the [LED_blink](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/wiki/LED-blink) example to use 8 independent counters for every LED of your Redpitaya-125-14 with independently controllable counter **incr** but common **resetn**. 
 
---
ℹ️ The AXI GPIO IP features only 2 register outputs. For more register outputs please use multiple instances of this IP or replace it by an [AXI4 Register Bank](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/tree/main/ip/AXI4-register-bank) IP instance, which has up to 16 independent register inputs/outputs. See [here](analog-echo#import-the-redpitaya-125-14-ip-library) for instruction to import the corresponding IP library.

---

2. Extend the [LED_blink.ipynb](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/jupyter_notebooks/LED_blink.ipynb) Jupyter Notebook to configure LED frequencies of the type:

    **f[i] = f0 + i * df**

    for **i=0,1...,7** and where **f0** is the base frequency and **df** the frequency increment.


## 2. PWM (Digital IO & Simulation)
In this assignment we are going to develop a [Pulse-Width Modulation (PWM)](https://en.wikipedia.org/wiki/Pulse-width_modulation) module. 

1. Based on the [counter.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/counter.vhd) or [counter.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/counter.v
), create a new VHDL module that has the following ports

|Name|In/Out | Width (bits) |Description |
|---|---|---|---|
|clk|in|1|System clock|
|resetn|in|1|System reset (active low)|
|incr_i|in|32|Internal counter increment per clock cycle| 
|duty_cycle_i|in|32|Internal counter threshold below (above) which *pwm_o = 1* (*pwm_o = 0*) |
|pwm_o|out|1|Pulse-width modulation output| 
  
2. Simulate and validate the new VHDL module (follow the instructions in [Behavioral Simulation](Behavioral-simulation)).

3. Connect the PWM module to the Redpitaya LEDs and verify that you can use it to dim the LED power.

4. Connect the PWM module to the *pwm_o* ports (requires to uncomment *PWM DAC* section in [redpitaya-125-14.xdc](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/sdc/redpitaya-125-14.xdc)) and verify on an oscilloscope that the you can use PWM in combination with the integrated low-pass filter to generate an analogue output.

**HINT** : If you have problems creating your own PWM module, see [pwm.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/pwm.vhd) or [pwm.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/pwm.v).

5. Have a look at this [lecture](https://www.fpga4fun.com/PWM_DAC.html) on PWM and 1-bit DACs and compare your PWM core with a Sigma-Delta modulator. Drive one LED with your PWM core an another with a Sigma-Delta core. Using the same base modulation frequency, the Sigma-Delta modulator should return a much smoother response (higher bandwidth).

**HINT** : Example codes for a direct comparison between 8 bit PWM, SDM can be found in [pwm_8bit.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/pwm_8bit.v), [sdm_8bit.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/sdm_8bit.v) and [tb_pwm_sdm.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/sim/assignments/tb_pwm_sdm.v).

6. (Advanced) Smooth LED pendulum wave:
 * Create a triangular waveform generator with configurable period and verify it via testbench or TCL stimulus file
 * Connect the triangular waveform generator to your PWM or SDM module and verify that now the LED is continuously transitioning from bright to dark and vice-versa.
 * Repeat the pendulum wave design but using this continuous driving of the 8 LEDs, the visual "wave" effect should be much clearer now.

## 3. Axi Stream Waveform Generator (Analog IO)
The AXI Stream interface is the golden standard for **continuous data flows**. A comprehensive introduction to this interface type can be found [here](https://www.youtube.com/watch?v=GyYmSZZor1s&t=223s).

The most commonly used signals for an AXI stream interface are:

|Signal name| Direction | Optional| Description|
|---|---|---|---|
|<interface_name>_tvalid| Master --> Slave | No | Indicates if the current data are valid. In many application this signal can be tied to 1.|
|<interface_name>_tdata| Master --> Slave | Yes| Contains the actual data to transmit. |
|<interface_name>_tlast| Master --> Slave | Yes (defaults to 1 if not present)| Indicates if the current sample is the last one to transmit. Typically only need within DMA transfers|
|<interface_name>_tready| Slave --> Master| Yes (defaults to 1 if not present)| Indicates if the slave interface is ready to accept new data.|

---
ℹ️ A data transaction is only performed when both *_tvalid* and *_tready* are asserted on the same clock cycle. As a result, this two signals can be used to throttle the data transaction, i.e. pausing the slave (via *_tvalid = 0*) until data are ready or pausing the master (via *_tready = 0*) until the slave is available for processing new data.

---


In this assignment we are going to convert the previously used counter and PWM modules and make their outputs AXI4-Stream compliant. You will be able to directly connect them to the DAC of your Redpitaya and create your own saw-tooth and square waveforms.

1. Open the [Analog-Echo](analog-echo) design example

1. Create a new VHDL module based on [counter.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/counter.vhd) or [counter.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/counter.v) where the 16 most-significant-bits (MSB) are connected to a *<interface_name>_tdata* output. 

2. Create a *<interface_name>_tvalid* output that is always 1.

3. Simulate the core.

4. Connect the generated module to the DAC of your Redpitaya and observe on an oscilloscope the generated analog waveform. You should observe a saw-tooth waveform.

5. Repeat steps (1)-(5) for a triangular waveform generator with configurable period.

**HINT** : If you have problems creating your own axis stream saw-tooth module, see [test_waveform.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/test_wave.vhd) or [test_waveform.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/test_wave.v).

### (Advanced) Create a BRAM-based configurable delay line between ADC and DAC of the analog echo.

1. Create a new IP instance of type _Block Memory Generator_.

2. Edit the IP:
  - Under _Basic_ tab:
    - Mode: Stand Alone
    - Memory Type: True Dual Port RAM
  - Under _Port A Option_:
    - Write Width: 16
    - Write Depth: Maximum delay in clk cycles (e.g. 8192 corresponds to 65.5us)

3. Create a Verilog/VHDL module that controls the _BRAM_PORTA_ and _BRAM_PORTB_ subports and has ans AXI Stream input interface and an AXI Stream output interface:
  - _addra_ and _addrb_ are driven by a continuously increasing counter with a configurable offset between them 
  - _clka_ and _clkb_ are tied to clk_125
  - _dina_ is connected to the __tdata_ subport of the AXI Stream input interface. _dinb_ is tied to 0.
  - _douta_ is left disconnected and _doutb_ is connected to __tdata_ subport of the AXI Stream output.
  - _ena_ and _enb_ are tied to 1 
  - _wea_ is tied to 1 and _web_ is tied to 0
  - _tvalid_ subport of the AXI Stream output interface is tied to 1 (for simplicity we assume that all clock cycles hold valid data, which is true for the ADC & DAC).

4. Instantiate your Verilog/VHDL module in your Vivado block design, connect it to your Block Memory Generator instance and to the ADC output and DAC input.

5. Instantiate a Register Bank IP that provides the configurable counter offset for your Verilog/VHDL module

6. (Optional) Drive the 2nd channel of your DAC with the _test_wave_ module. Only required if you do not want to use an external function generator when testing the design in step 8.

7. Create design wrapper, build bitstream and upload overlay to Redpitaya.

8. Test your analog delay module with a Jupyter Notebook that allows you to configure the counter offset. Inspect on your scope the in/out delay of your Redpitaya.

**HINT**: Please see [bram_delay_ctrl.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/bram_delay_ctrl.v) for a working example of the required BRAM control module.
 



## 4. DDS (Analog IO)
In this assignment we are going to use the [Vivado DDS compiler](https://docs.xilinx.com/v/u/en-US/pg141-dds-compiler) to generate configurable sin/cos waveforms.

1. Open the [Analog-Echo](analog-echo) design example.

2. Click on *Add Sources* (left control panel) and import:
   * Pre-configured DDS compiler IP instance: [dds_compiler_0.xci](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/dds/dds_compiler_0.xci)
   *  Simple HDL wrapper that formats the DDS outputs as AXi Streams: [dds_wrapper.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/dds/dds_wrapper.vhd) or [dds_wrapper.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/dds/dds_wrapper.v).

3. Remove the connection from ADC to DAC and insert the *dds_wrapper.vhd* with the *cos* and *sin* outputs connected to *dac_data_1* and *dac_data_2*, respectively.

4. Connect the *phase_incr*, *phase_off* and *phase_clr* to the outputs of a configurable  [AXI4 Register Bank](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/tree/main/ip/AXI4-register-bank) (part of the FPGA-Notes-for-Scientists IP library).

5. Create HDL wrapper and generate bitstream.

6. Create a Jupyter notebook to control the DDS:
   * **phase_inc = (frequency / 125 MHz) * 2^32**
   * **phase_off = (phase_offset / 360 degree) * 2^32** 

7. Verify the output on your oscilloscope

8. Extend the FPGA design to include [amplitude_ctrl.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/amplitude_ctrl.vhd) or [amplitude_ctrl.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/amplitude_ctrl.v)module before between the DDS and the DAC. The amplitude can be set via the AXI4 Register Bank.

9. Re-create HDL wrapper, generate bitstream and verify that you can also control the amplitude of the outputs.

10. DDS multi-tone generation:

      1. Create 4 separate hierarchies containing:
         * DDS wrapper
         * Amplitude control

      2. Use a AXI4 Register Bank to provide:
          * Separate *phase_inc*, *phase_off* and *amplitude* for each hierarchy (tone)
          * A common *phase_clr* to all hierarchies.

      3. Add the 4 *sin* outputs via a cascade of [stream_adder.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/stream_adder.vhd) or [stream_adder.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/stream_adder.v). Leave the 4 *cos* outputs disconnected. 

      4. Connect the output of the cascade to *dac_data_1* and disable *dac_data_2* (double click on the DAC IP and uncheck *Ch2 Enabled*).

      5. Re-create HDL wrapper, generate bitstream and verify that you are able to generate a linear combination of 4 frequency tones.

      6. Configure the frequency, phase and amplitudes to generate Square, Triangular... waveforms. To this end, have a look at the [Table of common Fourier series](https://en.wikipedia.org/wiki/Fourier_series#Table_of_common_Fourier_series)


## 5. DMA & Decimation (Analog IO)
In this assignment we are going to introduce a decimation logic that is capable of effectively slowing down an AXI Stream data flow.

1. Create a new VHDL / Verilog module with the following ports:

|Name|In/Out | Width (bits) |Description |
|---|---|---|---|
|clk|in|1|System clock|
|resetn|in|1|System reset (active low)|
|dec| in | 32 | Configurable decimation|
|data_i_tdata|in|16|Data in subport | 
|data_i_tvalid|in|1|Data in valid subport|
|data_i_tready|out|1|Data in ready subport| 
|data_o_tdata|out|16|Data out subport | 
|data_o_tvalid|out|1|Data out valid subport|
|data_o_tready|in|1|Data out ready subport| 

2. Edit the VHDL / Verilog module such that:
 * data_o_tdata = data_i_tdata
 * data_o_tvalid = data_i_tvalid every *dec* clock cycles and data_o_tvalid = 0 otherwise.
 * data_i_tready = data_o_tready every *dec* clock cycles and data_i_tready = 0 otherwise.

**Hint**: Have a look at the [stream_dec.vhd](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/stream_dec.vhd) or [stream_dec.v](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/hdl/assignments/stream_dec.v) to get inspired.

3. Test and verify your VHDL core via a behavioural simulation.

4. Open the previously created [DMA design](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/wiki/DMA-transfer) and insert decimation module right after the ADC output and another instance just before the DAC input.

5. Enable 2 additional outputs of the register bank to separately control both decimations (*dec* inputs).

6. Extend the [DMA_transfer.ipynb](https://github.com/dspsandbox/FPGA-Notes-for-Scientists/blob/main/jupyter_notebooks/DMA_transfer.ipynb) to set the decimations.

7. Try different DAC and ADC decimations and see how the acquired waveform gets effectively *streched* or *compressed*.

8. (Advanced) Make a different use of the decimated output stream and use it to control a DDS instance. E.g. you can use the decimated stream it to to define the carrier amplitude and create coherent RF pulse trains. 


