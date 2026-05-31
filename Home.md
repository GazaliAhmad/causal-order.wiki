<table border="0" cellpadding="0" cellspacing="0" style="border:none; border-collapse:collapse; margin-bottom:10px;">
  <tr style="border:none;">
    <td style="border:none; padding-right:8px;">
      <a href="https://github.com/GazaliAhmad/causal-order/actions">
        <img src="https://img.shields.io/github/actions/workflow/status/GazaliAhmad/causal-order/ci.yml?branch=main&style=flat-square&label=CI&color=blue&badgev=20260529" alt="CI Status">
      </a>
    </td>

    <td style="border:none; padding-right:8px;">
      <a href="https://github.com/GazaliAhmad/causal-order">
        <img src="https://img.shields.io/badge/Dependencies-0%20%2F%20Zero-black?style=flat-square" alt="Zero Dependencies Unified">
      </a>
    </td>

    <td style="border:none; padding-right:8px;">
      <a href="https://bundlephobia.com/package/causal-order">
        <img src="https://badgen.net/bundlephobia/minzip/causal-order" alt="Bundlephobia Size">
      </a>
    </td>

    <td style="border:none; padding-right:8px;">
      <a href="https://www.npmjs.com/package/causal-order">
        <img src="https://raw.githubusercontent.com/GazaliAhmad/causal-order/main/website/public/package-footprint-badge.svg" alt="Package Footprint">
      </a>
    </td>

    <td style="border:none; padding-right:8px;">
      <a href="https://github.com/GazaliAhmad/causal-order">
        <img src="https://img.shields.io/badge/Node.js-v24%20LTS%20Ready-green?style=flat-square" alt="Node Runtime">
      </a>
    </td>

    <td style="border:none; padding:0;">
      <a href="https://github.com/GazaliAhmad/causal-order">
        <img src="https://img.shields.io/badge/150k%20Stress%20Profile-Passed%20%E2%9C%93-orange?style=flat-square" alt="Stress Profile">
      </a>
    </td>
  </tr>
</table>

![causal-order banner](https://causal-order.gazali.one/readme-banner.svg)

An event integrity library for distributed systems that still use clocks, but cannot rely on one globally synchronized clock as the truth model.

`causal-order` helps developers design and run event processing, replay, and recovery flows without assuming the system has one perfect global time source.

It does not replace clocks or timestamps.
It helps when timestamp order alone is not enough to explain what happened.

Website:

* [Online Wiki](https://causal-order.gazali.one/wiki/)