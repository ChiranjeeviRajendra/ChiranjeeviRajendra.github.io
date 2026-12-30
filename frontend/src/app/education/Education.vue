<template>
  <section class="education" aria-label="Education">
    <article class="card">
      <h2>Master of Computer Application</h2>
      <dl>
        <dt>University:</dt><dd>University Of Mysore</dd>
        <dt>Year:</dt><dd>2024</dd>
        <dt>Grade:</dt><dd>First Class with Distinction</dd>
      </dl>
    </article>
    <article class="card">
      <h2>Master of Business Administration</h2>
      <dl>
        <dt>Institute:</dt><dd>B.N. Bahadur Institute Of Management Sciences</dd>
        <dt>Year:</dt><dd>2018</dd>
        <dt>Grade:</dt><dd>First Class</dd>
      </dl>
    </article>
  </section>
</template>

<style scoped>
.education {
  display: grid;
  gap: 22px;
}

dl {
  margin-bottom: 0;
}

dt {
  font-weight: 600;
}

dd {
  margin: 4px 0 16px;
}

dd:last-child {
  margin-bottom: 0;
}
</style>
