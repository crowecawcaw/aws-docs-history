

# Example: Submitting a quantum task to a QPU

Amazon Braket allows you to run a quantum circuit on a QPU device. The following example shows how to submit a quantum task to Rigetti or IonQ devices.

 **Choose the Rigetti Cepheus-1-108Q device, then look at the associated connectivity graph** 

```python
# import the QPU module
from braket.aws import AwsDevice
# choose the Rigetti device
device = AwsDevice("arn:aws:braket:us-west-1::device/qpu/rigetti/Cepheus-1-108Q")

# take a look at the device connectivity graph
device.properties.dict()['paradigm']['connectivity']
```

```python
{'fullyConnected': False,
 'connectivityGraph': {'0': ['1', '9'],
  '1': ['0', '2', '10'],
  '2': ['1', '3', '11'],
  '3': ['2', '4', '12'],
  '4': ['3', '5', '13'],
  '5': ['4', '6', '14'],
  '6': ['5', '7', '15'],
  '7': ['6', '16'],
  '8': [],
  '9': ['0', '10', '18'],
  '10': ['1', '9', '11', '19'],
  '11': ['2', '10', '12', '20'],
  '12': ['3', '11', '13', '21'],
  '13': ['4', '12', '14', '22'],
  '14': ['5', '13', '15', '23'],
  '15': ['6', '14', '16', '24'],
  '16': ['7', '15', '17', '25'],
  '17': ['16', '26'],
  '18': ['9', '19', '27'],
  '19': ['10', '18', '20', '28'],
  '20': ['11', '19', '21', '29'],
  '21': ['12', '20', '22', '30'],
  '22': ['13', '21', '23', '31'],
  '23': ['14', '22', '24', '32'],
  '24': ['15', '23', '25', '33'],
  '25': ['16', '24', '26', '34'],
  '26': ['17', '25', '35'],
  '27': ['18', '28', '36'],
  '28': ['19', '27', '29', '37'],
  '29': ['20', '28', '30', '38'],
  '30': ['21', '29', '31', '39'],
  '31': ['22', '30', '32', '40'],
  '32': ['23', '31', '33', '41'],
  '33': ['24', '32', '34', '42'],
  '34': ['25', '33', '35', '43'],
  '35': ['26', '34', '44'],
  '36': ['27', '37', '45'],
  '37': ['28', '36', '38', '46'],
  '38': ['29', '37', '39', '47'],
  '39': ['30', '38', '40', '48'],
  '40': ['31', '39', '41', '49'],
  '41': ['32', '40', '42', '50'],
  '42': ['33', '41', '43', '51'],
  '43': ['34', '42', '44', '52'],
  '44': ['35', '43', '53'],
  '45': ['36', '46', '54'],
  '46': ['37', '45', '47', '55'],
  '47': ['38', '46', '48', '56'],
  '48': ['39', '47', '49', '57'],
  '49': ['40', '48', '50', '58'],
  '50': ['41', '49', '51', '59'],
  '51': ['42', '50', '52', '60'],
  '52': ['43', '51', '53', '61'],
  '53': ['44', '52', '62'],
  '54': ['45', '55', '63'],
  '55': ['46', '54', '56', '64'],
  '56': ['47', '55', '57', '65'],
  '57': ['48', '56', '58', '66'],
  '58': ['49', '57', '59', '67'],
  '59': ['50', '58', '60', '68'],
  '60': ['51', '59', '61', '69'],
  '61': ['52', '60', '62', '70'],
  '62': ['53', '61', '71'],
  '63': ['54', '64', '72'],
  '64': ['55', '63', '65', '73'],
  '65': ['56', '64', '66', '74'],
  '66': ['57', '65', '67', '75'],
  '67': ['58', '66', '68', '76'],
  '68': ['59', '67', '69', '77'],
  '69': ['60', '68', '70', '78'],
  '70': ['61', '69', '71', '79'],
  '71': ['62', '70', '80'],
  '72': ['63', '73', '81'],
  '73': ['64', '72', '74', '82'],
  '74': ['65', '73', '75', '83'],
  '75': ['66', '74', '76', '84'],
  '76': ['67', '75', '77', '85'],
  '77': ['68', '76', '78', '86'],
  '78': ['69', '77', '79', '87'],
  '79': ['70', '78', '80', '88'],
  '80': ['71', '79', '89'],
  '81': ['72', '82', '90'],
  '82': ['73', '81', '83', '91'],
  '83': ['74', '82', '84', '92'],
  '84': ['75', '83', '85', '93'],
  '85': ['76', '84', '86', '94'],
  '86': ['77', '85', '87', '95'],
  '87': ['78', '86', '88', '96'],
  '88': ['79', '87', '89', '97'],
  '89': ['80', '88', '98'],
  '90': ['81', '91', '99'],
  '91': ['82', '90', '92', '100'],
  '92': ['83', '91', '93', '101'],
  '93': ['84', '92', '94', '102'],
  '94': ['85', '93', '95', '103'],
  '95': ['86', '94', '96', '104'],
  '96': ['87', '95', '97', '105'],
  '97': ['88', '96', '98', '106'],
  '98': ['89', '97', '107'],
  '99': ['90', '100'],
  '100': ['91', '99', '101'],
  '101': ['92', '100', '102'],
  '102': ['93', '101', '103'],
  '103': ['94', '102', '104'],
  '104': ['95', '103', '105'],
  '105': ['96', '104', '106'],
  '106': ['97', '105', '107'],
  '107': ['98', '106']}}
```

The preceding dictionary `connectivityGraph` lists the neighboring qubits for each qubit in the Rigetti device.

 **Choose the IonQ Forte-Enterprise-1 device** 

For the IonQ Forte-Enterprise-1 device, the `connectivityGraph` is empty, as shown in the following example, because the device offers *all-to-all* connectivity. Therefore, a detailed `connectivityGraph` is not needed.

```python
# or choose the IonQ Forte-Enterprise-1 device
device = AwsDevice("arn:aws:braket:us-east-1::device/qpu/ionq/Forte-Enterprise-1")

# take a look at the device connectivity graph
device.properties.dict()['paradigm']['connectivity']
```

```python
{'fullyConnected': True, 'connectivityGraph': {...}}
```

As shown in the following example, you have the option to adjust the shots (default=1000), the `poll_timeout_seconds` (default = 432000 = 5 days), the `poll_interval_seconds` (default = 1), and the location of the S3 bucket (`s3_location`) where your results will be stored if you choose to specify a location other than the default bucket.

```python
my_task = device.run(circ, s3_location = 'amazon-braket-my-folder', shots=100, poll_timeout_seconds = 100, poll_interval_seconds = 10)
```

The IonQ and Rigetti devices compile the provided circuit into their respective native gate sets automatically, and they map the abstract qubit indices to physical qubits on the respective QPU.

**Note**  
QPU devices have limited capacity. You can expect longer wait times when capacity is reached.

 With Amazon Braket, you can run QPU quantum tasks within certain availability windows. Quantum tasks run on a QPU only when the device is `ONLINE`. For more information about device status, see [QPU availability windows and status](braket-task-when.md#braket-qpu-availability). After you submit a quantum task, all corresponding data and metadata are stored reliably in the appropriate S3 bucket, including while the quantum task waits in the queue. As shown in the next section, you can recover your quantum task using `AwsQuantumTask` and your unique quantum task ID.