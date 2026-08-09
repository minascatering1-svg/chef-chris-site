/* Chef Chris — shared behaviour */
(function () {
  'use strict';

  /* ---- year ---- */
  document.querySelectorAll('[data-year]').forEach(function (el) {
    el.textContent = new Date().getFullYear();
  });

  /* ---- mobile nav ---- */
  var burger = document.querySelector('.burger');
  var links = document.querySelector('.navlinks');
  if (burger && links) {
    burger.addEventListener('click', function () {
      var open = links.classList.toggle('open');
      burger.setAttribute('aria-expanded', open ? 'true' : 'false');
    });
  }

  /* ---- bookings dropdown ---- */
  var toggle = document.querySelector('.drop-toggle');
  var drop = document.querySelector('.dropdown');
  if (toggle && drop) {
    toggle.addEventListener('click', function (e) {
      e.stopPropagation();
      var open = drop.classList.toggle('open');
      toggle.setAttribute('aria-expanded', open ? 'true' : 'false');
    });
    document.addEventListener('click', function (e) {
      if (!drop.contains(e.target) && e.target !== toggle) {
        drop.classList.remove('open');
        toggle.setAttribute('aria-expanded', 'false');
      }
    });
    document.addEventListener('keydown', function (e) {
      if (e.key === 'Escape') {
        drop.classList.remove('open');
        toggle.setAttribute('aria-expanded', 'false');
      }
    });
  }

  /* ---- journal tabs ---- */
  document.querySelectorAll('[data-tabset]').forEach(function (set) {
    var tabs = set.querySelectorAll('.tab');
    tabs.forEach(function (tab) {
      tab.addEventListener('click', function () {
        var target = tab.getAttribute('data-tab');
        tabs.forEach(function (t) {
          var on = t === tab;
          t.classList.toggle('active', on);
          t.setAttribute('aria-selected', on ? 'true' : 'false');
        });
        document.querySelectorAll('.panel').forEach(function (p) {
          p.classList.toggle('active', p.getAttribute('data-panel') === target);
        });
      });
    });
  });

  /* ---- gallery filters ---- */
  var filters = document.querySelectorAll('.filter');
  if (filters.length) {
    filters.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var cat = btn.getAttribute('data-filter');
        filters.forEach(function (b) { b.classList.toggle('active', b === btn); });
        document.querySelectorAll('.tile').forEach(function (tile) {
          var show = cat === 'all' || tile.getAttribute('data-cat') === cat;
          tile.style.display = show ? '' : 'none';
        });
      });
    });
  }

  /* ---- forms (demo handler) ---- */
  document.querySelectorAll('form[data-demo]').forEach(function (form) {
    form.addEventListener('submit', function (e) {
      e.preventDefault();
      if (form.querySelector('.sent')) return;
      /* honeypot */
      var hp = form.querySelector('.hp input');
      if (hp && hp.value) return;
      var msg = document.createElement('div');
      msg.className = 'sent';
      msg.setAttribute('role', 'status');
      msg.textContent = form.getAttribute('data-demo');
      form.appendChild(msg);
      msg.scrollIntoView({ block: 'nearest' });
    });
  });

  /* ---- prefill service from ?service= ---- */
  var params = new URLSearchParams(window.location.search);
  var svc = params.get('service');
  var svcField = document.getElementById('service');
  if (svc && svcField) {
    Array.prototype.forEach.call(svcField.options, function (o) {
      if (o.value.toLowerCase() === svc.toLowerCase()) svcField.value = o.value;
    });
  }
})();

/* ---- scroll reveal (single orchestrated pass) ---- */
(function () {
  if (!('IntersectionObserver' in window)) return;
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  var io = new IntersectionObserver(function (entries) {
    entries.forEach(function (e) {
      if (e.isIntersecting) { e.target.classList.add('in'); io.unobserve(e.target); }
    });
  }, { rootMargin: '0px 0px -8% 0px', threshold: 0.05 });
  document.querySelectorAll('main section > .wrap').forEach(function (el) {
    el.classList.add('rise');
    io.observe(el);
  });
})();
