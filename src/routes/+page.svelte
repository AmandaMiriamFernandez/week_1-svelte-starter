<script>
  const data = [
    { name: "Staten Island Chuck",  accuracy: 85 },
    { name: "Lander Lil",           accuracy: 80 },
    { name: "Gen Beauregard Lee",   accuracy: 75 },
    { name: "Concord Charlie",      accuracy: 70 },
    { name: "Gertie",               accuracy: 65 },
  ];

  const width = 500;
  const height = 400;
  const margin = { top: 50, right: 20, bottom: 80, left: 50 };
  const innerWidth  = width  - margin.left - margin.right;
  const innerHeight = height - margin.top  - margin.bottom;

  function yScale(value) {
    return innerHeight - (value / 100) * innerHeight;
  }

  const yTicks = [0, 20, 40, 60, 80, 100];

  const step = innerWidth / data.length;
  const bandWidth = step * 0.7;

  function xScale(i) {
    return i * step;
  }
</script>

<svg {width} {height}>
  <text class="title" x={width / 2} y={20}>
    America's Winter Predicting Groundhogs and Their Accuracy Rates
  </text>
  <g transform="translate({margin.left}, {margin.top})">

    <line x1={0} y1={0} x2={0} y2={innerHeight} stroke="black" />
    <line x1={0} y1={innerHeight} x2={innerWidth} y2={innerHeight} stroke="black" />

    {#each yTicks as tick}
      <line x1={-4} y1={yScale(tick)} x2={0} y2={yScale(tick)} stroke="black" />
      <text class="label" x={-8} y={yScale(tick)} text-anchor="end">{tick}%</text>
    {/each}

    {#each data as d, i}
      <rect
        x={xScale(i)}
        y={yScale(d.accuracy)}
        width={bandWidth}
        height={innerHeight - yScale(d.accuracy)}
        fill="steelblue"
      />
      <text
        class="label"
        transform="translate({xScale(i) + bandWidth / 2}, {innerHeight + 10}) rotate(-45)"
        text-anchor="end"
      >{d.name}</text>
    {/each}

  </g>
</svg>

<style>
  svg {
    display: block;
    overflow: visible;
    font-family: sans-serif;
  }

  .title {
    font-size: 13px;
    font-weight: bold;
    text-anchor: middle;
  }

  .label {
    font-size: 11px;
  }
</style>