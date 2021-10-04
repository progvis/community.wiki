1. Install the progvis client

`npm install progvis`

2. Add your client access token to your environment…

`export PV_TOKEN=<ACCESS_TOKEN>`

Or specify it when you instantiate the client object…

`const pv = new ProgVis('job_name', 1000, { token: <ACCESS_TOKEN> });`

3. Use ProgVis in your programs…

```javascript
import ProgVis from "progvis"; // 👈 include progvis

async function main() {
  const things = await getThingsToProcess();

  // opts = { token: <ACCESS_TOKEN> }
  const pv = new ProgVis("job_name", things.length, opts); // 👈 create instance

  while (things.length) {
    const result = await process(things.shift());
    pv.step();      // 👈 indicate you made some progress
    pv.log(result); // 👈 optionally log some stuff
  }

  pv.done(); // 👈 success OR pv.error() for failure
}

main();
```